# Larp - Free DLC Override Build

This fork is based on [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp).

## Changes in this fork

- The Windows release package includes the LARP Launcher.
- XStore durable licensing has an opt-in, exact-ID allowlist for the two free DLCs: `9PN4LLBR8RCH` and `9PLVSSH8849X`.

To enable the override, add this launch environment variable:

```text
LARP_XSTORE_LOCAL_DURABLE_IDS=9PN4LLBR8RCH,9PLVSSH8849X
```

Unset or empty leaves all durable licences invalid; other IDs are not accepted. The package does not include game files, personal save data, game paths, logs, or generated shader caches. Run `configure.cmd` to select your own installed game folder before launching. The release-provided `bin/shader-replace` assets remain part of the runtime package.