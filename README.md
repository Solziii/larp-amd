# Larp - Content Additions Override Build

This fork is based on [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp). And credit to [aaddrruuss/larp-launcher](https://github.com/aaddrruuss/larp-launcher) for the larp launcher that allows overrides.

## Changes in this fork

- The Windows release package includes the LARP Launcher.
- XStore durable licensing has an opt-in, exact-ID allowlist for the Content Additions: `9PN4LLBR8RCH` and `9PLVSSH8849X`.

To enable the override, add this launch environment variable:

```text
LARP_XSTORE_LOCAL_DURABLE_IDS=9PN4LLBR8RCH,9PLVSSH8849X
```
