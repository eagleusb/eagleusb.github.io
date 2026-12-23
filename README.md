# grumpycat tech stories

Built with Hugo and the Terminal theme.

[https://eagleusb.github.io](https://eagleusb.github.io)

## Local development

Use the Hugo version in `.tool-versions`. From the `develop` branch, run

```sh
git submodule update --init themes/terminal themes/cloak-email
hugo server
```

To test a production build without touching the deployment checkout in `public/`, run `hugo --enableGitInfo --minify --destination "$(mktemp -d)"`.
