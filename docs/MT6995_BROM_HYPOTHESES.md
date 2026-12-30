# MT6995 BROM hypotheses and unproven ideas

**Status:** 2026-12-30  
**Companion document:** [MT6995 BROM research dossier](MT6995_BROM_DOSSIER.md)

> **AI-assisted research notice.** This document collects hypotheses, tentative
> interpretations and proposed experiments related to the MediaTek MT6995
> BROM observations in the companion dossier. The research was assisted by AI
> tools. Nothing in this document should be cited as an established hardware or
> protocol fact unless it is independently verified. Some items were previously
> stated more strongly in working notes; where an item here conflicts with the
> dossier, the dossier's **OBSERVED**/**STATIC** statements take precedence.

The companion dossier records what was directly measured or statically decoded.
This document records what we think might explain it.

## 1. Interpreting BROM status codes

### 1.1 `0x70B5` on first E0/E2/E8 and on D7

**Observed facts:** `0x70B5` is returned after the length echo and before any
payload is accepted; first E2 per boot gives `0x70B5`, later E2 gives `0x1D0C`;
D7 header also returns `0x70B5`; stock `.106`/`.301` `libflash` and OPPO/SPFT
tools treat any status `> 0xFFF` as an error and abort before payload.

**Unproven interpretations:**

- `0x70B5` may be a generic "security precondition not satisfied" or "auth
  required/not ready" status rather than a verdict on a specific auth file.
- It may mean a prerequisite state/command is missing (for example a certificate
  or root-cert provisioning step, a security-state initialization, a feature
  flag, or an extended service authorization).
- It could be an ARB/version-gate status from the MT6995 platform. The number
  `arb 2092` (`0x82C`) appears in MTK/Chimera chip-server metadata for MT6995,
  but this value was not independently read from the device's eFuse in the
  documented experiments. Treat "ARB 2092 causes 0x70B5" as a hypothesis, not
  an established fact.
- It may be a new-generation status namespace that older host tools simply do
  not know; a newer host library or service flow might recognize it.
- It may relate to the `DAA` flag or a device security mode (e.g. a test/demo
  or service state) rather than to the auth blob content.

**Caveat against over-interpreting:** Because `0x70B5` arrives before payload,
it cannot by itself prove that any specific auth blob was parsed, its signature
was checked, or its version was compared. Earlier working notes described it as
"auth rejected" or "wrong auth"; those descriptions were interpretive.
Similarly, header-patched auth variants returning `0x70B5` do not prove where a
version field is checked.

### 1.2 Other statuses

- `0x7054` from E5/E6: meaning unknown; may indicate "unsupported/no root cert
  provisioned" or a generic security-state refusal. Not mapped in mtkclient or
  Penumbra at the time of research.
- `0x703A` from E4: unknown; could be an expected "not implemented in this
  config" or a security error. It is merely reported as a comment in
  mtkclient's source that `CMD_E4` returns `0x703A`.
- `0x1D0D` from E9 arguments `00..03`: unknown. It may be the command's
  informational/second-call class, an SLA-related status, or a selector-specific
  result. Legacy MT6260 clean-room documentation treats `0x1D0C` as the
  repeat/second-call class; `0x1D0D` is not clearly defined there.
- `0x7090` from E9 other args: likely invalid argument or unsupported selector,
  but unproven.
- `0x1D16` from D5 before DA: commonly named `DA_NOT_EXIST` in MTK tooling;
  the name is plausible but not independently proven from MT6995 ROM code.
- `0x1D07` / `0x1D08`: observed on unaligned/out-of-aperture register accesses;
  tooling names them invalid-address / wrong-block-like errors. The exact error
  taxonomy is host-tool convention, not demonstrated MT6995 ROM documentation.

## 2. Auth material, version binding, SOCID and server hypotheses

These are plausible from preloader strings, tool behavior and MTK ecosystem
patterns, but were not demonstrated at the MT6995 BROM E2 stage.

- **Version/ARB gating:** The `.106` `auth_sv5.auth` (same bytes as `.301`) may
  be too old for a `.201` device; a signed version inside the auth body may need
  to be at least some ARB/version value. Header patches at offsets `0x14`, `0x18`,
  `0x1A`, `0x1C` did not change `0x70B5`, which may mean the version is deeper
  in the signed body, or may simply be because the status is emitted before
  payload content is examined.
- **SOCID/device binding:** The preloader statically contains certificate/SOCID
  verification strings and `Find socid in cert2, check with device socid!`; a
  service tool may mint auth/DA per device or per build. Whether the BROM E2
  auth blob itself is SOCID-bound is unproven. No plaintext SOCID/MEID string was
  found in the held `.106` auth file.
- **Server-issued auth:** OPPO tools contain `NeedConnectServer`,
  `auth_sv5.auth`, `DAA_AUTH_FILE`, `all-in-one-signature.bin` and
  `secureboot.oppoer.me/signature/mtk` (private/intranet address). It is plausible
  that the matching auth is server-minted or requires service-account
  authorization. However, `flash.xsd`/`flash.xml` contain no server URLs, and
  local `SLA_Challenge.dll` copies perform SLA crypto without network imports;
  the exact boundary between local BROM protocol and OPPO service authorization
  is unresolved.
- **Generic auth files:** realme/OPPO-family or same-SoC newer auths might work
  if not cust/SOCID-bound and if version constraints are met. Attempts with the
  held local corpus all returned `0x70B5`, but because payload was not consumed
  they do not rule these in or out for a future precondition.
- **Certificate / E8 path:** `flash.xml` enables `send_cert_ex_cmd` (E8) and
  `sla_ex_cmd` (E3), and OPPO `FlashtoollibEx` implements `E8` with main/sub
  status words. It is possible that a newer OPPO host sends E8 first with a
  valid certificate that changes the E2 gate. The `.106` OFP has no separate
  cert file; whether `all-in-one-signature.bin`, a cert embedded in DA/auth, or
  a server-provided cert is required is unproven. Live E8 produced the same
  pre-upload `0x70B5` with no payload consumed.
- **E0 staging address and retention:** E0 payloads up to `0x1000` bytes were
  echoed cleanly, and family metadata mentions BROM payload/cert load addresses
  around `0x100A00` / `0x201000`. It is unproven whether the E0 payload actually
  lands at `0x100A00`, is retained, or can be made executable with a pre-auth
  jump; D5 returned `0x1D16` before auth.
- **`all-in-one-signature.bin`:** It is statically a signing/package blob with
  MediaTek X.509 material, not a demonstrated BROM auth/cert file. Its exact role
  at the BROM stage is unproven; in the 2026 DLL it is consumed at DA-stage.

## 3. Preloader boot-state hypotheses

**Observed facts:** preloader USB (`0e8d:2000/2001`, `22d9:0006`) was never
seen; volume keys produce at most a ~20 s dark window then BROM; `D6 JUMP_BL`
returns to BROM; the `.201` preloader contains the string
`[%s] invalid susbdl config '0x%x'` in `seclib_dl` lineage; a public MT6753
example shows that message with a branch-opcode-looking value `0xEA000008`.

**Unproven interpretations:**

- The preloader may be fatally stopping in `seclib_dl` at
  `invalid susbdl config` because it reads the config from an unexpected
  location/structure. The value resembling an ARM branch opcode suggests a
  layout/struct mismatch or a storage copy inconsistency.
- The offending state may live in `sec_ro`, `proinfo`, `seccfg`, `misc` or
  another boot/security partition left inconsistent by an aborted update/factory
  reset. None of these storage locations was directly inspected/modified.
- LK/recovery may be seeing download mode still armed in `misc`/bootctrl and
  returning to BROM after `D6`, or the preloader may be failing before its USB
  stack starts. The exact causal chain is unproven without UART/partition
  evidence.
- BOOT_MISC page `0x1800D000` is writable by BROM and its `0x444C` flag is
  honored by BROM, but the preloader binary shows no reference to that page;
  whether another BROM/BOOT_MISC field could steer boot or load address is
  unknown.
- UART pads on the preloader might expose the fatal message and bad config
  value, and might offer a repair path; no verified pad location or UART log was
  obtained for this model.

## 4. Exploit and bypass ideas (all unproven)

- **Kamakiri / BROM exploit:** Linecode overflow appears unavailable (SET_LINE_CODING
  accepts exactly 7 bytes; descriptor `0x02FF` unsupported), so the classic
  Kamakiri2 setup may fail on MT6995. However, the 2026 `Oplus_Mediatek.dll`
  contains a Kamakiri1/Kamakiri2 `auth_bypass` implementation using a
  `UsbControlTransport` and Kamakiri payload; its own connect logic only calls it
  for non-V6 chip protocols, and no tested MT6995 payload exists. Whether an
  adapted Kamakiri sequence could bypass auth on MT6995 is unknown.
- **E0 payload staging + register redirection:** If E0 writes a controlled blob
  at a known fixed address, register writes or a malformed jump might redirect
  execution pre-auth. Address, bounds checks and retention are unproven.
- **Over-length/`total_size` corruption:** The BROM receive loop has been
  associated with the auth header's `total_size` field. Tests at `total_size =
  0xD00` did not produce overflow effects; command-loop execution dominated.
  Trying modest values above `max_size`, carefully, is a possible future
  corruption probe, not an established bypass.
- **eFuse page writes:** The eFuse range `0x10160000–0x10160FFF` is exposed via
  D1/D4 without auth. Altering controller/config registers to disable DAA/SBC or
  change auth state is an idea. OTP/eFuse writes are irreversible/high-risk and
  the MT6995 eFuse map is not established; no eFuse writes have been made.
- **BOOT_MISC/register-field fuzzing:** Only the `0x444C`/timeout bit is
  understood; other fields could affect boot slot/load behavior. Speculative.
- **Preloader-side download mode:** If preloader USB could be restored (UART,
  repair, or storage-state fix), the preloader might accept a DA without BROM
  auth. The 2026 tool's preloader path and public PMX110/MT6995 work are
  references, but no working preloader entry was observed on this unit.
- **Hardware fault injection:** Voltage/clock glitching during E2 auth or eFuse
  checks is a hypothetical last resort if opening the device is acceptable.
- **USB DA/descriptor tricks:** Alternative USB control paths or a different
  transport binding may expose register access, but no pre-auth memory write
  primitive was established.

## 5. Host-tool and protocol-evolution hypotheses

- **Newer host semantics:** The `.201` device may use BROM status/protocol
  semantics newer than `.106` `libflash` and the 2026 preview tool. A newer
  OPPO/MediaTek service tool might recognize `0x70B5` as an expected state and
  follow a different sequence (for example E8 first, a different order, or a
  server-supplied token/auth file). No such tool has been analyzed yet.
- **E8 trailing word:** The extra `0x0000` after E8 status may be a main/sub
  status word, an echo artifact, or an unimplemented extension. Its framing and
  meaning are unresolved.
- **E9 purpose:** E9 could be a newer identity/security/certificate command,
  argument selector, or an implementation detail of this BROM generation. Only
  its single-byte argument/status behavior is observed; whether it has a data
  phase or state transition is unproven.
- **E1/E7 identity scope:** E1 returns 16-byte MEID and E7 returns 32-byte SOCID
  pre-auth. Whether either can be used for authentication, version negotiation
  or a server challenge is unproven; they do not change the E2 status in the
  tested sequence.
- **`flash.xml` option implementation:** `sla_ex_cmd`/`rnd_socid`/`send_cert_ex_cmd`
  exist in flash.xml and in the 2026 DLL/SLA plugins, but stock `libflash` does
  not parse them. Which host component is authoritative for them and whether
  they affect the first E2 precondition remains unresolved. Since SLA is clear
  in `0x6E5`, SLA options may be inert until a different configuration or DA
  stage.
- **Status-namespace mapping in public tools:** mtkclient/penumbra lack a name
  for `0x70B5`; adding mappings and logging is useful for community tooling, but
  a name is not a root-cause explanation.

## 6. Unverified MT6995 chip-table fields in the 2026 preview patch

The 2026 preview `Oplus_Mediatek.dll` lacks MT6995 in its chip table. To reach
the auth flow in a patched test, an in-memory entry was derived from MT6991/
MT6993 and local metadata:

- hwcode/dacode `0x1529`, name `MT6995`, protocol 6 (V6 XML), UART
  `0x16000000`, watchdog `0x1c010000`, BROM/DA payloads `0x100a00`/`0x201000`,
  SEJ `0x1800e000`, eFuse `0x10160000`.
- MEID/SOCID addresses `0x1008ec`/`0x100934` were borrowed from MT6993 and are
  **unverified** for MT6995.
- These fields were sufficient for the patched DLL to load/reach the connect
  path in Wine but were never validated against a successful MT6995 connection.
  Do not copy them into `mtkclient`/`penumbra` as facts without confirmation.

## 7. Suggested next experiments (ordered by cost)

1. **Read-only precondition probes on a fresh boot:** deepen E9 framing (does
   any argument trigger a data phase or state change?); test E8 with status
   words without assuming payload; test whether any order of identity/cert/
   security commands changes first-E2 status. Do not send payload after
   `>0xFFF`.
2. **Status-space mapping:** compare exact statuses across malformed lengths,
   config flags, and commands; capture any newer host tool's logs on MT6995.
3. **Newer artifact/tool search:** inspect newer OPPO service tools, `.201`/
   `.301` OFP/service packages and host DLLs for a `0x1529` chip entry, E8/E9
   support, or status mapping for `0x70B5`; capture USB traffic if a working
   service flow is available.
4. **Preloader diagnosis:** if hardware access is acceptable, identify UART
   pads and capture the preloader boot log; inspect `sec_ro`/`proinfo`/`misc`/
   `seccfg` only after a DA or alternate read path exists.
5. **Exploit research:** only with a concrete new hypothesis (e.g. E0 staging
   address verification, adapted Kamakiri sequence) and with read-only safety;
   avoid eFuse writes until the fuse map is understood.

## 8. Claims from earlier working notes that should be read with care

- "The `.106` auth is rejected/invalid" — `0x70B5` occurs before payload; the
  auth content may not have been inspected. This remains an open question.
- "ARB 2092 causes 0x70B5" — ARB 2092 came from chip-server metadata, not a
  direct eFuse read; the causal link to `0x70B5` is not established.
- "The preloader fatals at `invalid susbdl config`" — the image contains that
  string and behavior is consistent with a preloader failure, but no UART fatal
  log was captured on this unit.
- "The 768-byte auth wall" — an un-drained echo/backpressure artifact, later
  confounded by command-loop execution; not a protocol limit.
- "The 0x31C stop is auth content rejection" — the stop matches embedded `D5`
  command behavior after E2 returned `0x70B5`; the payload was executed as
  commands, not consumed as an auth blob.
- "E4/E5/E6/E8/E9 are unimplemented in the host" — for the specific stock
  `libflash` and SPFT6 binaries; OPPO FlashtoollibEx has E8, and the 2026 DLL
  has no E8/E9 senders. Other/newer tools may differ.
- "PMX110 unlock kit works for CPH2913" — it requires booted Android/ADB and
  there is no confirmed CPH2913 support in its public issue; not usable on this
  BROM-only unit as-is.
