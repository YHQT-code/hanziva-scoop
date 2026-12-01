# HANZIVA Scoop bucket

Install native Windows command-line tools from HANZIVA Labs with [Scoop](https://scoop.sh/).

## Install BundleDiff

```powershell
scoop bucket add hanziva https://github.com/YHQT-code/hanziva-scoop
scoop install hanziva/hanziva-bundlediff
bundlediff --version
```

Windows x64 and Arm64 use separate release archives. Scoop checks each archive against its pinned SHA-256 digest and exposes `bundlediff` on your path. The native executable has no Node.js dependency.

## Compare two manifests

```powershell
bundlediff .\before.json .\after.json
bundlediff --include-paths .\before.json .\after.json
```

The default JSON contains change counts. Add `--include-paths` to include file paths, sizes and SHA-256 evidence. Exit code `0` means the manifests match, `1` means they differ, and `2` reports an input, usage or output error.

[Source and documentation](https://github.com/YHQT-code/hanziva-bundlediff)
