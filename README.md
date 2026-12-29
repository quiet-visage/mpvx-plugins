# The plugins that mpvx offers

This is the list behind **Settings → Plugins → Get plugins…** in the [mpvx](https://github.com/quiet-visage/mpvx) video player. Each plugin has one file, `plugins/<id>.json`. mpvx downloads the list as `index.json` from the latest release and only uses it if its signature is right.

## Proposing a plugin

Open a pull request that adds or changes one file. A plugin needs:

- public source and a license
- releases that GitHub Actions builds in the plugin's own repository, with an [attestation](https://docs.github.com/en/actions/concepts/security/artifact-attestations)
- [immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) turned on

`permissions` must be the same as in the plugin's `mpvx-plugin.json`. A listed version can't be changed or removed afterwards. If one turns out to be harmful, it goes into `revoked`, and mpvx stops it wherever it is installed. The format is in [mpvx's Plugin System Spec, §11.3](https://github.com/quiet-visage/mpvx/blob/main/docs/plugin-system-spec.md).

## Publishing the list

Only the owner can do this, because the key is kept offline. With mpvx's source beside this folder:

```sh
tool=../mpvx/scripts/plugin-index/plugin-index.py
gh release download --pattern index.json --dir published --clobber     # not for the first list
$tool build plugins --serial 2 -o index.json                           # one higher than the published one
$tool check index.json --previous published/index.json --download
$tool sign index.json --key /path/to/current.pem
$tool verify index.json --public 850abdd8ed8255144d90126c761ca1fafc11b44ca9aebc2af43d7ae410dab2ec
gh release create list-2 index.json index.json.sig --title "List 2" --notes ""
```

The list expires after 90 days. 30 days later mpvx starts to warn before it installs something, so a new one is due by then even if nothing has changed.
