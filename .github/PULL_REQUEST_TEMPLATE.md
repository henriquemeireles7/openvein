## Summary

<!-- Describe what this PR changes and why in 1-3 concise bullets. -->

- 

## Related Issue

<!-- Link any related issue or discussion, e.g., Closes #123 -->

## Verification

- [ ] `blood check && blood test` passes locally (offline, `$0` spend)
- [ ] `clot check . --strict && clot secrets .` reports zero findings
- [ ] Added deterministic offline regression test(s) for bug fixes or new behavior
- [ ] Preserved Layer 2 boundaries (`openvein.core` stays `caps: []`; no imports from `spine` or apps)
- [ ] Confirmed zero secrets, vault passphrases, or personal paths in diff or fixtures

## Notes for Reviewers

<!-- Optional: breaking CLI/JSON contract changes, benchmarks, or follow-up items. -->
