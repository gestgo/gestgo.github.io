# Gest documentation

The source of <https://gestgo.github.io/>, the documentation of [Gest](https://github.com/gestgo/gest). It is built with [Hugo](https://gohugo.io/) and the [Lotus Docs](https://github.com/colinwilson/lotusdocs) theme.

## Run it locally

You need Go and the extended version of Hugo **0.160.1**. The latest Hugo cannot build the site, because its Sass compiler no longer accepts the Bootstrap version of the theme.

```bash
git clone --recurse-submodules https://github.com/gestgo/gestgo.github.io
cd gestgo.github.io
hugo server
```

## Where things are

| Path | Contents |
|---|---|
| `content/docs/` | The pages |
| `data/landing.yaml` | The home page |
| `hugo.toml` | Site settings |

A push to `master` builds and publishes the site.
