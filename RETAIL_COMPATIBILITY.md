# Retail compatibility investigation

Status: investigation only; no payload changes or hardware validation.

Baseline: upstream ElKerninoStuff v0.1.4 (475ef35b3e9db29f71624e223ae3c461a46d0677), PS5 firmware 14.23. Related upstream report: https://github.com/Fenix46/kstuff-ng-14.xx/issues/5.

## Scope

Investigate launch regressions affecting legitimately licensed retail applications with a supported minimum firmware. Preserve native license checks, signature verification, cryptographic integrity and firmware compatibility checks. A title requiring newer system software is a separate compatibility issue.

## Validation plan
- [ ] Compare the baseline against upstream changes after v0.1.4.
- [ ] Record launch error, title version, required firmware, loader version and whether other payloads are active. Remove personal details before sharing logs.
- [ ] Establish a control case using an authorized retail title that officially supports firmware 14.23.
- [ ] Compare normal launch behavior against the baseline. Identify the first divergence without changing authorization or verification outcomes.
- [ ] Review proposed fixes for effects on retail launch, unsupported firmware rejection, invalid-license rejection and save data.
- [ ] Document build provenance and test on authorized hardware before calling a fix stable.

Keep all original saves and backups untouched. Do not publish console identifiers, account information or license files. No successful launch or fixed kstuff.elf is claimed at this stage.
