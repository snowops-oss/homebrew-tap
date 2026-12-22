# snowops-oss/homebrew-tap

Homebrew formulae for [SnowOps Labs](https://labs.snowops.net).

```bash
brew install snowops-oss/tap/labctl
labctl start
```

`labctl start` downloads the lab to `~/snowopslabs` and installs what is missing
(Docker, k3d, kubectl, helm). Upgrade with `brew upgrade labctl`.

The formula is written by the release workflow of
[snowops-oss/snowopslabs](https://github.com/snowops-oss/snowopslabs) on every
release. Report problems there.
