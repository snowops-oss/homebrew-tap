# snowops-oss/homebrew-tap

Homebrew formulae for [SnowOps Labs](https://labs.snowops.net).

```bash
brew install snowops-oss/tap/snowopslabs
labctl start
```

The package is `snowopslabs` and installs the `labctl` command. The `labctl`
formula in Homebrew itself is an unrelated tool.

`labctl start` downloads the lab to `~/snowopslabs` and installs what is missing
(Docker, k3d, kubectl, helm). Upgrade with `brew upgrade snowopslabs`, then `labctl get --upgrade` to bring the lab to the same release.

The formula is written by the release workflow of
[snowops-oss/snowopslabs](https://github.com/snowops-oss/snowopslabs) on every
release. Report problems there.
