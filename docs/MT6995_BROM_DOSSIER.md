# MediaTek MT6995 BROM research dossier (OPPO CPH2913 / Find X10 Pro Max)

**Status:** 2026-12-30  
**Companion document:** [MT6995 BROM hypotheses and open ideas](MT6995_BROM_HYPOTHESES.md)

> **AI-assisted research notice.** This dossier was compiled with the assistance
> of AI tools from live device probes, static binary analysis, host-tool
> inspection and experimental logs produced in December 2026. It is an
> independent, best-effort technical record, not an official MediaTek or OPPO
> specification. The observations come from a single retail handset and from
> analysis of specific firmware/tool versions. Verify independently before
> relying on this material for flashing, repair or security decisions.

## 0. Confidence and scope

Labels used in this document:

- **OBSERVED** — captured from the physical CPH2913 unit over USB BROM or from
  its boot/preloader interaction.
- **STATIC** — obtained by reading firmware, libraries or binaries; not a live
  protocol observation.
- **TOOL** — behavior or naming used by existing host tools (stock `libflash`,
  OPPO FlashtoollibEx, SP Flash Tool, the 2026 OplusTool preview, mtkclient or
  Penumbra), reported for comparison.
- **UNPROVEN** — interpretation or proposed mechanism. Details and further
  speculation are collected in the companion
  [hypotheses document](MT6995_BROM_HYPOTHESES.md).

No storage, partition, preloader or eFuse writes were performed during the
research recorded here. The test device remains recoverable by service-centre
reflash.

## 1. Executive summary

- The target is an OPPO Find X10 Pro Max **CPH2913** (`k6995v1_64`, MediaTek
  MT6995) that enumerates only as BootROM USB **`0e8d:0003`**. Preloader USB
  mode was never reached.
- BROM identifies the chip as hwcode **`0x1529`** with hw subcode `0x8a00`,
  HW version `0xca01`, SW version `1`, and target config **`0x6E5`**.
- **`0x6E5`** decodes (using mtkclient's configuration mapping) as SBC enabled,
  DAA enabled, SLA disabled, SWJTAG enabled, root-certificate-required clear,
  memory read/write authentication enabled, and command `0xC8` blocked.
- The central blocker is the **`E2 SEND_AUTH` pre-upload status `0x70B5`**:
  - The first `E2` in a boot echoes the command and the declared length, then
    returns 16-bit status `0x70B5` before any auth payload is accepted.
  - Later `E2` calls in the same boot return `0x1D0C` (a repeat/second-call
    status also known from MTK tooling as `CmdExecMoreThanOnce`).
  - The official `.106`/`.301` `libflash.1.0.0.so` treats both as an error
    because it requires status `<= 0xFFF`.
- `D7 SEND_DA` also returns **`0x70B5`** immediately after the header and
  wedges the BROM. `D5 JUMP_DA` before a DA exists returns **`0x1D16`**.
- Sending a payload after a status `> 0xFFF` does **not** upload auth or DA
  data: the BROM is still in its command loop and treats payload bytes as
  commands. This was demonstrated with embedded `E6`, `FD` and `D5` bytes.
- E1 (`MEID`) and E7 (`SOCID`) work pre-auth and return valid identity data
  with final status `0x0000`; however, they do not change the `E2` result.
- E4, E5 and E6 are status-only on this unit (`0x703A`, `0x7054`, `0x7054`
  respectively). E9 is an implemented single-argument command (`00..03` ->
  `0x1D0D`, other arguments -> `0x7090`). None of these probes changes the
  first-`E2` `0x70B5` result.
- The `.106` and `.301` `auth_sv5.auth` files are byte-identical (2,272 bytes).
  Because `E2` returns `0x70B5` before payload, the content of the auth blob
  has not been validated in the live failure path; do not describe `0x70B5` as
  proof that a particular auth file's signature is wrong.
- Host tools examined do not explain or bypass the gate:
  - Stock `.106`/`.301` `libflash.1.0.0.so` implements only E0/E2/E3 with a
    `<= 0xFFF` status requirement and does not parse extended feature options.
  - OPPO `FlashtoollibEx.dll` implements an `E8` extended-certificate path but
    still requires pre-upload status `< 0x1000`.
  - SP Flash Tool V6.2404 `flash.dll` is older, implements only E0/E2/E3, and
    uses the same `< 0x1000` requirement.
  - The 2026 OplusTool preview `Oplus_Mediatek.dll` has no MT6995 chip-table
    entry, has no E8/E9 command sender, tolerates the `0x70B5` return code at
    E0/E2, and then fails at D7 because D7 requires header status `<= 0xFF`.
    Its `BromCommands::auth_bypass` is a legacy Kamakiri/USB-control path used
    only for non-V6 protocols and is skipped for MT6995's V6 XML protocol.
- What is **not** established: the meaning of `0x70B5`, whether it reflects a
  missing precondition/state, an auth-file binding/version rule, a newer
  protocol requirement, or something else. The companion hypotheses document
  records candidate explanations separately.

## 2. Device, boot state and identifiers

**OBSERVED on the unit:**

- Product/model: OPPO Find X10 Pro Max CPH2913; board `k6995v1_64`; SoC
  MT6995 (MediaTek Dimensity 9600); hwcode `0x1529`; hw subcode `0x8a00`.
- Installed build known from prior session records:
  `CPH2913_17.0.1.201(EX01)`, build ID `CP2A.260605.016`, security patch
  2026-11-01.
- USB enumeration: BootROM only, `0e8d:0003`. Preloader USB IDs
  (`0e8d:2000`, `0e8d:2001`, `22d9:0006`) were never observed.
- The BROM can re-enumerate/disconnect if left idle; a genuine power cycle
  requires disconnecting power for roughly 10 seconds. A quick USB replug does
  not power-cycle the SoC and can resume an old BROM state.
- If the BROM is wedged after an aborted probe, a ~10-second unplug/replug
  restores a fresh BROM.
- `D6 JUMP_BL` returns status `0x0000`, resets the port and re-enumerates as
  BROM `0e8d:0003`; it does not reach Fastboot/preloader USB.
- Holding volume keys (Vol-, Vol+, both) did not produce preloader USB. Vol-
  produced a reproducible ~20-second dark window before BROM returned.
- The `.201` preloader image contains the string
  `[%s] invalid susbdl config '0x%x'` in `seclib_dl` lineage. The exact runtime
  fatal text was not captured over UART; see the hypotheses document.

**Target config `0x6E5` (`D8`):**

| Field | Value |
|---|---|
| Raw target config | `0x000006E5` |
| SBC | enabled |
| SLA | disabled |
| DAA | enabled |
| SWJTAG | enabled |
| Root certificate required | false (`0x6E5 & 0x10 == 0`) |
| Memory read authentication | enabled |
| Memory write authentication | enabled |
| Command `0xC8` blocked | enabled |
| EPP | disabled (per mtkclient decode) |

Device-specific MEID/SOCID values were read from BROM (see E1/E7 below). They
are omitted from this public dossier to avoid publishing hardware identifiers;
the response lengths and status framing are documented.

## 3. BROM session mechanics

### 3.1 Handshake and session

- Fresh BROM handshake: write `0xA0`, read `0x5F`; then write `0x0A`, `0x50`,
  `0x05` and read the expected inverted replies (`0xF5`, `0xAF`, `0xFA`).
- Already-active session: `0xA0` returns `0xA0`.
- `FD` (get hardware code) returns `fd` followed by `15 29 00 00`, matching
  hwcode `0x1529`.
- Watchdog: `D4` write to `0x1C010000` with value `0x22000064` is accepted; the
  write status is `0x0033` and readback shows `0x64`. The change persists until
  a real power cycle.

### 3.2 Register aperture (`D1` read / `D4` write)

Only three blocks answered for `D1`/`D4`; everything else tested returned
`0x1D08` (wrong memory block), and unaligned access returned `0x1D07`:

| Block | Verified range | Notes |
|---|---|---|
| WDT | `0x1C010000`–`0x1C010FFF` | `0x125` at +0, `0xFFE0` at +4; boundary checks verified |
| eFuse | `0x10160000`–`0x10160FFF` | Read-only probes only; do not write eFuse casually |
| BOOT_MISC / download flag | `0x1800D080`–`0x1800D11F` | `0x1800D080` read `0x444C0015`, `0x1800D108` read `1` |

- `0x16810000` (UFSHCI), `0x16800000` (UFS PHY), `0x16840000`, UART
  `0x16000000`, BROM/DRAM/SRAM windows and other tested addresses returned
  `0x1D08`.
- In the earlier Windows session, usbser binding caused `D1`/`D4`
  refusals (`0x1D08`/`0x1A1D`); binding WinUSB resolved them. On Linux,
  `D1`/`D4` also worked over the raw CDC tty during later sessions
  (`brom_open.py` read/wrote the watchdog register directly).
- `0xDA` SysRegionAccess behavior was not consistent across probes: raw/linecode
  testing answered at offset 0 with status 0/zeros; a later WinUSB probe
  returned `0x1A1D` (refused). No usable pre-auth memory access through `0xDA`
  was established.

### 3.3 USB line coding / descriptor observations

- `GET_LINE_CODING` (`0xA1 0x21`) answered with length 7; length 8 stalled.
- `SET_LINE_CODING` (`0x21 0x20`) accepted exactly 7 bytes; lengths 8–24 stalled
  at the status stage (Linux pyusb EPIPE) but left the device alive.
- Descriptor request `0x80 0x06 0x02FF` was not implemented; `0x0200`
  descriptors answered normally. `0x02FF` stalled regardless of index/length.
- These observations are relevant because the older Kamakiri2 linecode
  overflow expects an overlong SET_LINE_CODING copy.

## 4. Observed BROM commands and statuses

All rows in this section are **OBSERVED** on the CPH2913/MT6995 unit unless
marked otherwise. Lengths are big-endian unless noted.

| Command | Name/role (tool naming) | Observed wire behavior on MT6995 |
|---|---|---|
| `A0` | handshake | Fresh: `A0` -> `5F`, then `0A/50/05` -> inverted echoes. Active: `A0` -> `A0`. |
| `FD` | get hardware code | Echo `fd`, then `15 29 00 00` (hwcode `0x1529`). |
| `FE` | get preloader version / probe | Echo `fe`; interpreted by stock `libflash` as BROM/no preloader. |
| `FF` | probe command | Returned one byte `05` in an early probe. |
| `FC` | chip-id/read command used by 2026 tool | **STATIC/TOOL:** used by the 2026 tool before `D8`; no MT6995-specific live result recorded here. |
| `DF` | print BROM log | Echo `df`; u32 log length `0x00000002`; body `0a 0d` (CRLF); u16 status `0x0000`. |
| `DD` | GET_BROM_LOG / framed log | Echo `dd`; u32 length `2`; body `0a 0d`; no verdict text observed. |
| `D8` | get target config | Echo `d8`; u32 config `000006e5`; u16 status `0x0000`. |
| `D1` | register read | Returns register data inside the three apertures above; otherwise `0x1D08` (unaligned `0x1D07`). |
| `D4` | register write | Write status `0x0033` accepted for tested WDT/BOOT_MISC writes; WDT readback verifies `0x64`. |
| `D6` | JUMP_BL | Returns status `0x0000`, then port disappears and re-enumerates as BROM. |
| `D7` | SEND_DA | Header fields echoed; returns `0x70B5`; payload writes stall/wedge. Treat as session-ending. |
| `D5` | JUMP_DA | Echoes `d5` and the 4-byte address; pre-auth returns u16 `0x1D16` and does not jump. |
| `E0` | SEND_CERT | Echo `e0`; length echo; pre-upload status `0x70B5` first, `0x1D0C` on later calls in the same boot (lengths `0x40`, `0x300`, `0x8E0`, `0x1000` tested). Payload sent anyway echoed 1:1; no tail/verdict; D7 unchanged. |
| `E1` | get MEID | Echo `e1`; u32 length `0x10`; 16-byte data; u16 status `0x0000`. Works pre-auth. |
| `E2` | SEND_AUTH | Echo `e2`; length echo; pre-upload status `0x70B5` on first call, `0x1D0C` on later calls. No payload accepted in the live failure path. See §5. |
| `E3` | SLA challenge/qualify_host | **STATIC/TOOL:** not exercised live in these probes; SLA bit is clear in `0x6E5`, so stock `libflash` skips it. |
| `E4` | GenExpirationId | Echo `e4`; returned status `0x703A` (observed after a following read); no expiration data captured. |
| `E5` | SendRootCert | Echo `e5`; u32 length echo; u16 status `0x7054` for lengths `0x40` and `0x420`; repeat calls repeat `0x7054`. No payload sent. |
| `E6` | GetRootCertInfo | Echo `e6`; immediate u16 status `0x7054`; a following length write was only echoed; no cert data. |
| `E7` | get SOCID | Echo `e7`; u32 length `0x20`; 32-byte data; u16 status `0x0000`. Works pre-auth and matches the earlier SOCID read. |
| `E8` | SendCertWithStatus | Echo `e8`; length echo; first call pre-upload status `0x70B5`, later call `0x1D0C`, each followed by an extra `0x0000` word. After sending payload anyway, bytes echoed 1:1, ZLP accepted, no tail; D7 still `0x70B5`. |
| `E9` | unknown/unmapped command | Echo `e9`; one argument byte echoed; args `00..03` -> u16 status `0x1D0D`; args `04`, `AA`, `74` -> u16 status `0x7090`. Repeat calls returned the same result; FD stayed alive. |
| `88` | SendDebugAuth | Echo `88`; 4-byte length was echoed (`00000040`); no status or data returned; state not a clean known command state afterward. |
| `DA` | SysRegionAccess | Inconsistent/refused in probes (`0x1A1D` on one WinUSB probe); no pre-auth memory access established. |
| `70`, `71` | unimplemented probes | No reply in early tests. |

### 4.1 Status values observed and how tools classify them

| Status | Where observed | Notes |
|---|---|---|
| `0x0000` | DF, D8, E1/E7 final status, D6, etc. | Success in the contexts where expected. |
| `0x1D0C` | Later `E2`/`E0`/`E8` calls in one boot | Matches the second-call/repeat status named `CmdExecMoreThanOnce` in MTK tooling. Not a payload-accept trigger on its own. |
| `0x1D0D` | `E9` args `00..03` | Meaning not established here. |
| `0x1D16` | `D5` before any DA | Commonly called `DA_NOT_EXIST` in MTK tooling. |
| `0x1D07` | Unaligned `D1`/`D4` | Wrong alignment / invalid access. |
| `0x1D08` | `D1`/`D4` outside aperture | Wrong memory block. |
| `0x1A1D` | `0xDA` probe / some early register probes | Refused/unsupported in that state. |
| `0x0033` | `D4` writes | Accepted write status on this BROM. |
| `0x703A` | `E4` | Status-only; no named mapping established here. |
| `0x7054` | `E5`, `E6` | Status-only; no root-cert data returned. |
| `0x7090` | `E9` with args other than `00..03` | Invalid/unsupported argument result? Meaning unproven. |
| `0x70B5` | First `E0`/`E2`/`E8` per boot; `D7` header | **The auth/DA wall status on this unit.** Not named in mtkclient or Penumbra status tables at the time of research. Meaning is not established by BROM source; see hypotheses. |

## 5. The `E2` auth wall (detailed evidence)

### 5.1 Official V6 pre-auth sequence, replayed live

Stock `.106` `libflash.1.0.0.so` implements the V6 pre-auth sequence as
`FE -> DF -> optional E0 -> D8 -> E2` (plus optional E3 only if SLA bit is set).
Replaying that sequence on a fresh BROM produced:

1. `FE` -> `fe` (BROM echo; no preloader).
2. `DF` -> echo, log length `2`, body `0a 0d`, status `0x0000`.
3. `D8` -> echo, config `0x000006e5`, status `0x0000`.
4. `E2` with the `.106` `auth_sv5.auth` declared length `0x8E0`:
   - echo `e2`;
   - length echo `000008e0` matched;
   - pre-upload status **`0x70B5`**;
   - no payload sent by the official rule because `0x70B5 > 0xFFF`;
   - post-probe `FD` returned `fd 15 29 00 00` (BROM alive).
5. A cold boot (power cycle, not a warm reset/D6) still returned `0x70B5`.

This rules out a missing `FE/DF/D8` prefix as the cause. No dedicated BROM
`.cert` file was supplied in the `.106` OFP (it does contain
`all-in-one-signature.bin`, a signing blob); E0 is optional unless a cert file
is supplied.

### 5.2 `E2` framing and per-boot behavior

Observed framing:

```
host -> E2
BROM -> e2                       (echo)
host -> u32 BE length
BROM -> u32 BE length             (echo)
BROM -> u16 BE status             (0x70B5 first, 0x1D0C later)
```

- First `E2` of a boot returned `0x70B5` for declared lengths tested,
  including `0x40`, `0x8E0` and `0xD00`.
- Every later `E2` in the same boot returned `0x1D0C`, including declared
  lengths `0`, `0x40`, `0x100`, `0x7E0`, `0x8D0`, `0x8E0`, `0xD00`.
- The declared length is echoed before the status, so the command/echo framing
  itself works.
- The BROM does not read a payload after status `0x70B5`/`0x1D0C`; it returns to
  the command loop.
- The `.106` and `.301` `auth_sv5.auth` files are byte-identical (2,272 bytes,
  SHA-256 `360c3bf30208132934da27a5514a0e3f6372b7776771634215c5c72900c3f5b7`),
  so switching `.106` to `.301` auth does not change that input.

### 5.3 Sending payload after a non-success status executes commands

This is the most important trap in the earlier data:

- After `E2` returned `0x70B5` (or `0x1D0C`), sending payload bytes caused the
  BROM to echo them and execute bytes that match command opcodes as commands.
- A controlled 0x40-byte payload containing `E6` at offset 0x04 and `FD` at
  offset 0x10 produced responses `70 54` after the embedded `E6` and
  `15 29 00 00` after the embedded `FD`, while the BROM remained alive.
- Sending the unmodified `auth_sv5.auth` after one or two E2 calls produced
  embedded command responses at offsets corresponding to command bytes in the
  auth container, including `D5` at offset `0x317` (and its 4-byte address),
  which returned `0x1D16` (`DA_NOT_EXIST`) and stalled/wedged the session at
  about `0x31C` payload bytes.
- Therefore the old observation “the auth stopped at 0x31C” is command-loop
  behavior, not auth-content parsing/rejection. The full auth only transits as
  a clean stream if the BROM is in a receive state; on this unit the `E2`
  pre-upload status never opened that state.
- E0/E8 behave the same way: payload sent after their error status is echoed,
  can execute embedded commands, and does not change `D7`. In a clean E0 test
  with all-`0xAA` payloads, E0 echoed up to `0x1000` bytes with no tail/status
  and D7 still returned `0x70B5`.
- E2’s echo stream also contained the status words as interleaved bytes in
  some captures (offsets `0x25`/`0x2D` and later statuses); these words are not
  present in `auth_sv5.auth` and are consistent with command-loop execution,
  not payload content. A drain loop that did not match payload bytes against
  expected echo caused an earlier mistaken “768-byte auth wall”; the wall was
  un-drained echo/TX buffer backpressure.

### 5.4 `E0` and `E8` are not a shortcut around E2

- `E0 SEND_CERT` has the same first-call `0x70B5`, later `0x1D0C` pattern for
  lengths `0x40`, `0x300`, `0x8E0`, `0x1000`.
- `E8 SEND_CERT_WITH_STATUS` has the same first/second-call statuses with an
  additional `0x0000` word after each status. After sending a payload anyway,
  no final verdict was observed and D7 stayed `0x70B5`.
- `D7 SEND_DA` with a real DA1 header (address `0x02000000`, length
  `0x171594`, signature length `0x114`) echoed the header and returned
  `0x70B5`; payload writes were not consumed (only USB endpoint FIFO accepted
  about 0x400 bytes before timeouts) and the BROM wedged.
- `D5 JUMP_DA` before any DA returns `0x1D16` and does not jump.
- `E5`/`E6` return `0x7054`; `E4` returns `0x703A`; `E9` returns `0x1D0D` or
  `0x7090`; none changes E2 or D7.

### 5.5 Precondition probes that were tested and did not help

- `FE -> DF -> D8 -> E2` (official order): still `0x70B5`.
- `E1` then `E7` then all `E9` args (`00..03`, `04`, `AA`, `74`) on a fresh
  boot, then first `E2`: still `0x70B5`. FD/D8 stayed healthy.
- Cold boot, `D6` reset, both volume keys, and key combos: still `0x70B5` or
  no preloader entry.
- Various local auth variants (header-patched `.106` auths for version fields,
  Vivo/OPPO DA swaps, `all-in-one-signature.bin` as auth/cert) all returned
  `0x70B5` at the pre-upload step; because the payload is not consumed, these
  tests do not prove the auth bodies were invalid.
- `D1`/`D4` register window, BOOT_MISC writes, UART/idle probes: did not
  produce a pre-auth DA or change E2.

## 6. Artifacts, hashes and static preloader notes

### 6.1 Auth and DA artifacts tested

| Artifact | Size | SHA-256 |
|---|---|---|
| `.106` `IMAGES/auth_sv5.auth` | 2,272 B (`0x8E0`) | `360c3bf30208132934da27a5514a0e3f6372b7776771634215c5c72900c3f5b7` |
| `.301` `IMAGES/auth_sv5.auth` | 2,272 B | `360c3bf30208132934da27a5514a0e3f6372b7776771634215c5c72900c3f5b7` |
| `.106` `DA_BR.bin` | 2,188,224 B | `0356df23dd868fda1caf521359fe9148ed6929eb7446e0423c6d37a255bbbf45` |
| `.301` `DA_BR.bin` | 2,192,328 B | `a18d15db4841727d5c6112235eb0043ff302f9b236b62ec2ad537fe554129a0d` |

- The `.106`/`.301` auth files are identical; DA differs between `.106` and
  `.301` (`.301` adds OPPO key-negotiation/digest strings in static analysis).
- `auth_sv5.auth` (`0x8E0` bytes) is an MTK `MMM`/`FILE_INFO` container with
  inner `MMM` sections, a shared 256-byte policy block at offset `0x2B8`,
  and a signature at the end. The policy block (SHA-256
  `a4d153a00223708f3b9aff8f638d7f2c40f47e8091d6b461bd0aec9aeed8213c`) is
  byte-identical in the `.106` preloader at `0x156008`/`0x16D798`, in
  `DA_BR.bin` at `0x1FFA98`, and in `auth_sv5.auth` at `0x2B8`.
- `.106` and `.201` preloaders share the policy block set (`.106` offsets
  `0x155008`/`0x16C798`/`0x155108` in the raw image; `.201` dump offsets
  `0x156008`/`0x16D798`/`0x156108`). The `.201` preloader dump is 1,499,136 B,
  SHA-256 `f4f7888c3870f11924ff1c8c776a0f2b1f9eec6dc25aa9e79f86e459762316ea`.
- `all-in-one-signature.bin` (`.106`: 175,168 B, SHA-256
  `1ae916aa5f836b905375888f93eab203c28903d1f6ab5fd2fe3f519b1813ab47`) was
  supplied as cert/auth in probes and produced `0x70B5`; it is a signing blob,
  not a demonstrated BROM auth file.
- The stock `.106` `flash.xml` has BROM option names `sla_ex_cmd`,
  `rnd_socid`, `send_cert_ex_cmd`, `soc_id_half_data=N`; `flash.xsd` is a
  local schema with those switches and no server/URL elements.

### 6.2 Preloader static observations

- The `.201` preloader is an MT6995 image with `platform/mt6995/...` paths and
  OPPO/security strings including `PL_SECURITY_CERT_PARSER_AND_VFY`,
  `[%s] Find socid in cert2, check with device socid!`,
  `[%s] Expected img_hash(sz: %d) in cert2:`, `[%s] img auth ok/fail`,
  `seclib_img_auth_load_sig`, and `seclib_brom_meta_mode`.
- The preloader statically contains the string
  `[%s] invalid susbdl config '0x%x'` (reported offset `0x105ab5`), and a
  public MT6753 panic example uses the same string/lineage with value
  `0xEA000008`. The exact device runtime panic was not captured; see the
  hypotheses document.
- The preloader does not contain a static SHA-256/SHA-1/MD5 of the held DA or
  auth files; expected hashes are supplied at runtime by the DA certificate.
- The `.201` preloader binary itself shows no reference to page `0x1800D000`
  (the BOOT_MISC page BROM exposes), consistent with key/BOOT_MISC probes
  failing to reach preloader USB (static observation; see hypotheses for the
  causal interpretation).
- No `sec_ro`/`proinfo`/`seccfg` reads/writes were performed in these BROM
  experiments; no storage was modified.

## 7. Host tool and public-tooling findings (static/offline)

### 7.1 Stock `libflash.1.0.0.so` (`.106` and `.301` identical)

Static (headless IDA) and symbol analysis:

- `xml_scatter_reader::get_flash_xml_cfg` reads only `flash-mode.dagent`; it
  does not parse `<feature-options>`, `sla_ex_cmd`, `rnd_socid`,
  `send_cert_ex_cmd` or `soc_id_half_data`.
- `BootRom::security_verify_connection` flow:
  1. `FE get_preloader_version`: if preloader exists, skip auth verification.
  2. `DF print_bootrom_log` (unsupported `-3` tolerated).
  3. Optional `E0 send_cert_file` if cert buffer non-empty.
  4. `D8 get_security_config`; require `(config & 0x2) || (config & 0x4)`
     (SLA or DAA). If no auth buffer: `BROM said that Need AUTH file.`
  5. `E2 send_auth_file`; then re-read `D8`; only if SLA bit `0x2` is set and a
     callback is supplied, call `qualify_host` (`E3`).
- `E0` and `E2` handlers:
  - write command byte; read echo;
  - write u32 BE length; read u32 echo;
  - read u16 pre-upload status; **if `> 0xFFF` throw**
    `BROM_SCMD_SEND_AUTH error. code 0x%X` (or `...CERT...`);
  - write payload; read u16 checksum; read u16 final status; **if `> 0xFFF`
    throw**.
  - No special case for `0x1D0C`, no E8 main/sub path, no alternate threshold.
- `qualify_host` (`E3`) requires an SLA callback; sends `E3`, reads u16
  status `<= 0xFFF`, reads u32 challenge length + bytes, byte-swaps adjacent
  pairs; callback input is the first 32 bytes of the ASCII SOCID hex string
  (obtained via E7) plus the swapped challenge; sends output length/signature
  with status checks.
- `get_security_config` (`D8`) returns the full 32-bit config (does not mask
  high bits); `0x6E5` has DAA bit set and SLA bit clear, so stock `libflash`
  skips `qualify_host`.

### 7.2 OPPO `FlashtoollibEx.dll` and `SLA_Challenge.dll` (2024-era 5.9.18)

- `send_cert_file_cmd_ex` (`send_cert_file`) sends **`E8`**, reads command/length
  echoes, reads u16 pre-upload status **`< 0x1000`** requirement, writes
  payload, then reads three u16 words with two statuses checked `< 0x1000`
  (`BROM_SCMD_SEND_CERT_EX ... main error code ... sub error code ...`).
  The live MT6995 E8 status `0x70B5` is above this threshold, so the same wall
  applies.
- `qualify_host` loads `SLA_Challenge.dll` and calls `SLA_Feature_Config()` to
  choose callback input: return 0 (or missing export) -> challenge only;
  return 1 -> 16-byte prefix; return 2 -> 32-byte prefix. It sends `E3` and
  checks status `< 0x1000`.
- The shipped `Oppo flash tool/SLA_Challenge.dll` is a tiny local PE32 DLL with
  no network imports and no `SLA_Feature_Config` export; other copies found on
  the Windows drive include an SPFT6 copy returning 2 (local RSA crypto, no
  network imports), a 33 KB manual-dialog MFC build returning 1, a 287 KB
  Xiaomi `SLA_Challenge1.dll` variant forwarding to `account_auth.exe` via
  pipe, and a 7 MB packed `SLA_Challenge.dll` whose behavior remains
  dynamic-unpack-pending.
- `FTLibMtkCore.dll`/`FTLibMtk.dll` contain OPPO authorization strings
  (`auth_sv5.auth`, `DAA_AUTH_FILE`, `all-in-one-signature.bin`,
  `NeedConnectServer`, `Get sign data from sever error`, intranet-signing
  strings). These are image/service authorization strings, not proof of a BROM
  precondition for E2.

### 7.3 SP Flash Tool V6.2404 `flash.dll`

- Older than the `.106` library (`AutoScript_V6_4.7` vs `V6_4.15`).
- Implements `E0`/`E2` with pre-upload/final status `< 0x1000` checks (`>=0x1000`
  throws), `E3` with 32-byte SOCID prefix + swapped challenge, no E8/E9/main-sub
  handling.
- No MT6995-specific auth/DA assets; `SPFlashToolV6.exe` has auth/cert file
  selectors but no OPPO account/service-account flow.

### 7.4 OplusTool preview v4.2026.009 (`Oplus_Mediatek.dll`)

Static analysis of the pristine DLL (14,495,744 B, SHA-256
`1a920deae17ced71ccebb68dd3381316a88525844d7bb008b381eb529a45f24e`):

- Native chip table at RVA `0x167860`, 88 entries × `0x70`, contains MT6991
  (`0x1357`) and MT6993 (`0x1471`) but **no MT6995 `0x1529`**. Without a
  chip-table patch, connect returns native code 6 before D8/auth.
- Correct call chain: `oplus_mtk_connect_brom` (`0x1800e4060`) ->
  `FUN_18002bd90` (top-level connect/DA selection) -> `FUN_1800270f0`
  (transport/boot setup) -> `FUN_180027860` (BROM handshake/FD/FC/D8/E0/E2 and
  legacy fallback).
- Exact V6 status handling:
  - `E0` (`FUN_18002e390`): pre-upload status `<= 0xFF` proceeds; `> 0xFF`
    returns code 4 without payload.
  - `E2` (`FUN_18002e830`): pre-upload status `< 0xFF` proceeds; `0x1D0C`
    returns code 0 without payload; `>= 0xFF` (including `0x70B5`) returns
    code 4 without payload. Final status accepts `0x1D0C` or `<= 0xFF`.
  - Connect treats return values 0 and 4 as non-fatal (`test eax,0xfffffffb`),
    re-reads D8, and continues, logging `authentication rejected; continuing
    Sources-compatible authentication flow`.
  - `D7` (`FUN_18002fb00`) requires header status `<= 0xFF`; `0x70B5` returns
    code 5 without payload. `oplus_mtk_upload_da` calls D7 first, so the tool
    tolerates E2 rejection and then fails at D7.
- Static scan of all BROM command-send callers found **no E8 or E9 path** in
  this DLL. Its V6 BROM auth path is E0/E2 only.
- `BromCommands::auth_bypass` (`FUN_1800305c0`, proven via ten RTTI lambda
  vftables) is a legacy Kamakiri2/Kamakiri1 `UsbControlTransport` exploit
  (`USB control transport unavailable`, `Kamakiri payload is empty`,
  `Kamakiri2 and Kamakiri1 exploit sequences failed`). It is called only when
  BROM mode is active and chip protocol **!= 6**; for MT6995's V6 XML protocol
  6 it is skipped.
- BROM SLA (`oplus_mtk_brom_sla_begin_v1`, `0x1800e8fe0`) checks the SLA bit; if
  clear (as in `0x6E5`) it returns without sending E3. E1/E7 boot identity code
  exists post-auth (gated on a context option bit); `all-in-one-signature.bin`
  is consumed at DA-stage (`SECURITY-SET-ALLINONE-SIGNATURE`/DA SLA), not as a
  pre-auth BROM command.
- The preview package's DLLs are Themida/WinLicense-protected; host integrity
  needed the package to be launched from `C:\OplusTool` under Wine, and
  on-disk DLL edits trigger a `File corrupted!` dialog. This is tool packaging
  behavior, not a BROM property.

### 7.5 Public/open-source tooling landscape (as of 2026-12-30)

- `bkerler/mtkclient`: no MT6995 (`0x1529`) chipconfig/payload; status table
  lacks `0x70B5`; `E2` requires status `< 0xFF` or maps `0x1D0C` to
  `NO_AUTH_NEEDED`; open PR `#481` raises the threshold to `<0x1000`, still
  below `0x70B5`.
- `shomykohai/penumbra`: enum names `0xE3 SlaChallenge`, `0xE4 GenExpirationId`,
  `0xE5 SendRootCert`, `0xE6 GetRootCertInfo`, `0xE8 SendCertWithStatus` exist,
  but `E4/E5/E6/E8` methods and `E9` are not implemented; status mapping lacks
  `0x70B5`; no `0x1529` definition.
- `sakuraedltool-sys/sakuraedl`: same gaps; only `E0/E2/E3` paths.
- `asprintf/IndestructibleDecomp` clean-room MT6260A BROM (legacy reference)
  documents classic E4/E5/E6 semantics, `<0xFF` success convention, one-shot
  statuses, and target-config bit `0x10` as root-certificate-required; no
  0x70B5 status.
- `TKgbUssr/PMX110-Unlock-Kit`: booted-Android ADB temporary-root unlock kit for
  PMX110/MT6995; not usable on this BROM-only unit; its public issue asks about
  CPH2913 support.
- No public report of the MT6995 `0x70B5` wall, `E9`, or OPPO
  `sla_ex_cmd`/`send_cert_ex_cmd` implementation was found in the searched
  sources as of the above date. Absence of a search hit is not proof that no
  such work exists.

## 8. Negative results and traps to avoid

- **Do not send a payload after a status `> 0xFFF`** (on this unit `0x70B5` or
  `0x1D0C`) if you intend an upload. The bytes will be processed as BROM
  commands; embedded `E6`, `FD`, `D5`, `E9`, etc. execute.
- **D7 wedges the BROM** after returning `0x70B5`; a fresh ~10-second unplug is
  required before further probes.
- **D5 pre-auth** only returns `0x1D16`; it does not jump to the E0-staged
  payload.
- **D6** resets back into BROM `0e8d:0003`; it does not reach `22d9:0006` or
  Fastboot.
- **Linecode overflow** is unavailable: SET_LINE_CODING accepts exactly 7
  bytes; descriptor `0x02FF` is unsupported. The Kamakiri2 linecode setup
  therefore fails before its `0xDA` step on this BROM.
- **0x70/0x71** are not implemented (no reply).
- **D1/D4** only expose the WDT, eFuse and 160-byte BOOT_MISC aperture; UFSHCI
  `0x16810000` and RAM are outside it.
- **E0/E8 payload staging** with arbitrary/all-`0xAA`/auth-sized data did not
  change D7; do not assume it programmed a certificate.
- **Auth header patches and DA swaps** did not change `0x70B5`; because the
  pre-upload status occurs before payload, those tests cannot establish that
  the auth content is accepted or rejected.
- **The old “768-byte/0x31C auth wall”** was a combination of un-drained E2
  echo/TX backpressure and, later, command-loop execution of embedded `D5`;
  it is not a payload-size limit.
- **The 2026 tool's `auth_bypass`** is not used for V6 XML protocol 6; do not
  assume the preview tool exercises Kamakiri on MT6995.

## 9. Reproduction and safety notes

- Use a fresh BROM session: unplug power for ~10 seconds, reconnect, and
  perform the `A0/0A/50/05` handshake.
- For raw Linux tty probes, `/dev/ttyACM0` worked with `cdc_acm`; for register
  `D1`/`D4` probes, a WinUSB binding was needed in the Windows capture rig.
- Immediately stop commands that return a status `> 0xFFF` unless deliberately
  testing command-loop behavior; never stream a payload as auth/DA after such a
  status.
- Do not issue D7 if you want to continue probing in the same session.
- Keep experiments read-only: no partition, preloader, misc, seccfg or eFuse
  writes. The device is still recoverable by OPPO service-centre reflash.
- Original probe scripts and raw evidence are retained in the research
  workspace (for example `tools/official_preauth_probe.py`,
  `tools/e1_e7_e9_probe.py`, `tools/e5_mtk_probe.py` and the corresponding
  `evidence/` logs). The key wire sequences are documented above so a result
  can be checked independently.

## 10. Open questions

1. What is the exact meaning of BROM status **`0x70B5`** on MT6995? Why does the
   first `E0`/`E2`/`E8` of a boot return it before payload?
2. What precondition, command, host flow or service authorization, if any,
   changes `E2` from `0x70B5` to a status that accepts payload?
3. What are the exact semantics/framing of E8's trailing `0x0000` word, E9
   arguments `00..03`, E4, E5 and E6 on MT6995?
4. Are `.106`/`.301` auth and DA artifacts valid for a `.201` device once a
   first-auth precondition exists? (Current data cannot answer this because
   the payload is not consumed in the `0x70B5` path.)
5. Is a newer OPPO/MediaTek host tool or service flow required, and does it use
   E8, E9, a different command order, or a server-minted auth/authorization
   step?
6. Which MT6995 preloader/boot-state condition prevents preloader USB
   enumeration, and is it related to the `invalid susbdl config` string?

See [MT6995_BROM_HYPOTHESES.md](MT6995_BROM_HYPOTHESES.md) for unproven
explanations, candidate mechanisms and suggested experiments.
