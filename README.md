# Larp - AMD 4.3 Test & Content Additions Override Build

This fork builds on [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp). The AMD package is based on [Iceboerg's 4.3 test release](https://github.com/iceboerg00/larp-amd/releases/tag/v2026.12.06-amd-4.3-test1), with its matching runtime files and shaders.

The Windows package includes [LARP Launcher](https://github.com/aaddrruuss/larp-launcher) by Aaddrruuss, based on [ReVIctory](https://github.com/ReTerryDavis/ReVIctory), for launching the game and applying launch overrides.

## Changes in this fork

- The Windows release package includes the LARP Launcher.
- The AMD 4.3 test build and matching package assets are from Iceboerg and contributors.
- XStore durable licensing has an opt-in, exact-ID allowlist for the Content Additions: `9PN4LLBR8RCH` and `9PLVSSH8849X`.

To enable the override, add this launch environment variable:

```text
LARP_XSTORE_LOCAL_DURABLE_IDS=9PN4LLBR8RCH,9PLVSSH8849X
```

## Credits

- **AMD 4.3 test build and AMD-specific changes:** [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd).
- **LARP source project:** [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp) and its contributors.
- **Launcher:** [LARP Launcher](https://github.com/aaddrruuss/larp-launcher) by Aaddrruuss, based on [ReVIctory](https://github.com/ReTerryDavis/ReVIctory) by ReTerryDavis.
- **XStore allowlist and this fork's release integration:** Solziii.
- **Inherited project credits:** [VIctory](https://github.com/Marvisak/VIctory), [Darner](https://github.com/tyr0nsur/Darner), and [XCL](https://github.com/ivall/xcl).

See `LICENSE` for licensing information.
