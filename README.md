# Flora Scoop Bucket

Install [Scoop](https://scoop.sh/) first, then add this bucket and install the
Flora Agent:

```powershell
scoop bucket add flora-suite https://github.com/flora-suite/scoop-flora
scoop install flora-agent
```

The `flora-agent` manifest supports Windows amd64 and arm64. It is published
automatically after each `flora-suite/flora-agent` GitHub Release.
