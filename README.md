# Chirpy Starter

[![Gem Version](https://img.shields.io/gem/v/jekyll-theme-chirpy)][gem]&nbsp;
[![GitHub license](https://img.shields.io/github/license/cotes2020/chirpy-starter.svg?color=blue)][mit]

A minimal, ready-to-use template for creating a blog with the [**Chirpy**][chirpy] Jekyll theme. Get up and running in minutes with all critical files pre-configured.

## Why This Starter Exists

When installing Chirpy through [RubyGems.org][gem], Jekyll can only read a subset of theme files (`_data`, `_layouts`, `_includes`, `_sass`, `assets`) and limited `_config.yml` options from the gem. As a result, users cannot enjoy the full out-of-the-box experience that Chirpy offers.

To unlock all features, the following files must be present in your Jekyll site:

```shell
.
├── _config.yml
├── _plugins
├── _tabs
└── index.html
```

This starter bundles those files from the latest **Chirpy** release along with a [CD][CD] workflow, so you can start writing immediately.

## Usage

Check out the [theme's docs](https://github.com/cotes2020/jekyll-theme-chirpy/wiki).

## Local Dev Container (behind a corporate proxy)

This repo's `.devcontainer/devcontainer.json` is adjusted to work on a corporate network where a proxy inspects (re-signs) TLS traffic and blocks some downloads.

| Problem | Cause | Fix in `devcontainer.json` |
| --- | --- | --- |
| `Bundler::Fetcher::CertificateFailureError` for rubygems.org | The corporate proxy re-signs HTTPS traffic; the container doesn't trust its root CA | `onCreateCommand` installs `certs/proxy-root.pem` into the system CA store; `SSL_CERT_FILE` and `NODE_EXTRA_CA_CERTS` point Ruby and npm at it |
| `Bundler::PermissionError` writing to `/usr/local/bundle/cache` | The `jekyll:2-bullseye` image has a root-owned gem directory | Use the `jekyll:2-bookworm` image |
| `403 Forbidden` / `SSL_read: unexpected eof` for `*-aarch64-linux-gnu.gem` | The corporate proxy is blocking prebuilt native gems (restricted file type) | `BUNDLE_FORCE_RUBY_PLATFORM=true` installs source gems and compiles them locally |

### Getting started

1. Export your proxy's root CA from the macOS keychain (skip if `certs/proxy-root.pem` already exists):

   ```shell
   mkdir -p certs
   security find-certificate -c "<Proxy Root CA name>" -p /Library/Keychains/System.keychain > certs/proxy-root.pem
   ```

2. In VS Code, run **Dev Containers: Rebuild Container**. A plain reopen is not enough, because `onCreateCommand` only runs when the container is created.
3. Start the site with `bash tools/run.sh` and open <http://127.0.0.1:4000>.

> **Notes**
>
> - The first `bundle install` is slower because native gems (e.g. `google-protobuf`, `sass-embedded`) are compiled from source.
> - On a network without the proxy, you can remove `BUNDLE_FORCE_RUBY_PLATFORM` for faster installs. The CA step is harmless to keep.
> - The proper long-term fix is asking your IT/security team to allow `rubygems.org/gems/*` downloads.

## Contributing

This repository is automatically updated with new releases from the theme repository. If you encounter any issues or want to contribute to its improvement, please visit the [theme repository][chirpy] to provide feedback.

## License

This work is published under [MIT][mit] License.

[gem]: https://rubygems.org/gems/jekyll-theme-chirpy
[chirpy]: https://github.com/cotes2020/jekyll-theme-chirpy/
[CD]: https://en.wikipedia.org/wiki/Continuous_deployment
[mit]: https://github.com/cotes2020/chirpy-starter/blob/master/LICENSE
