![kawaii umi](https://cloud.githubusercontent.com/assets/1013641/19618351/d96cd784-9882-11e6-9359-06362aae0a41.jpg)

A simple introduction to [love-arrow-shoot](https://github.com/team-kke/love-arrow-shoot).

## Directory Structure

```
src/
   Config.hs
   Option.hs
   Server.hs
   Server/
         Proxy.hs
         Setting.hs
         Setting/
                API.hs
                Static.hs
```

## Modules

Modules are 1-on-1 matches to source files under the directory structure.

### Config

YAML config parser. A config is like below:

```yaml
# A sample config

# Port number to listen to
port: 3000

# Basic auth for __setting__ access
username: "test"
password: "pass"
```

- `port` is used to run Warp server instance
- `username` and `password` are used to ask basic auth when accessing `/__setting__` (`Server.Setting`)

### Option

Command-line option parser. CLI option is like below:

```
❯ love-arrow-shoot --help
love-arrow-shoot - A super simple reverse proxy on Warp

Usage: love-arrow-shoot (-c|--config FILE) (-s|--static DIR)

Available options:
  -h,--help                Show this help text
  -c,--config FILE         Config file
  -s,--static DIR          Directory to static files
```

- `-c,--config` directs a config file (YAML)
  - A sample is included in this repo.
- `-s,--staitc` directs a directory containing static files for `/__setting__` (`Server.Setting.Static`)
  - The static assets are included within this repo, so you can just give the directory path.

### Server

An HTTP Server. It's a [Wai application](https://hackage.haskell.org/package/wai-3.2.1.1/docs/Network-Wai.html#t:Application). It has `Server.Proxy.proxyServer` and `Server.Setting.settingServer`
as its sub applications.

- Hackage - wai: https://hackage.haskell.org/package/wai
- Yesod - Web Application Interface: http://www.yesodweb.com/book/web-application-interface

#### Server.Proxy

A Wai Application to proxy HTTP requests according to proxy settings. It proxies requests with
a path not starting with `/__setting__`.

<img height='20' src='https://cloud.githubusercontent.com/assets/1013641/19618427/2e499416-9885-11e6-9e27-ee26883ef360.jpg'> It dynamically reads proxy settings set by `Server.Setting.API`.

- Hackage - http-reverse-proxy: https://hackage.haskell.org/package/http-reverse-proxy

#### Server.Setting

A Wai Application to provide web UI to configure proxy settings. It will handle requests with
a path starting with `/__setting__`. Specifically, if a request path starts with `/__setting/api`,
it will be handled by `Server.Setting.API.settingAPIServer`. Otherwise, it will be handled by
`Server.Setting.Static.settingStaticServer`.

To access the setting server, a username and password pair should be provided. It requires
[basic auth](https://en.wikipedia.org/wiki/Basic_access_authentication) for users to log in.
The auth pair is set in a config file (YAML).

- Hackage - wai-extra: https://hackage.haskell.org/package/wai-extra

##### <img height='20' src='https://cloud.githubusercontent.com/assets/1013641/19618427/2e499416-9885-11e6-9e27-ee26883ef360.jpg'> Server.Setting.API

A Wai Application to handle API request to configure proxy settings. It does the following:

- GET `/__setting__/api/proxy` Return a list of proxy settings
- POST `/__setting__/api/proxy` Register a new proxy setting
- DELETE `/__setting__/api/proxy` Remove a proxy setting

Param types should be decided.

A proxy setting will be a triple of a regular expression, a host, and a port. As you can imaging,
it represents that a request with a path matching the regular expression will be proxied to
the host and port.

Settings are order-sensitive. A path will be checked in the setting order. Settings should be consistent.

##### <img height='20' src='https://cloud.githubusercontent.com/assets/1013641/19618427/2e499416-9885-11e6-9e27-ee26883ef360.jpg'> Server.Setting.Static

It provides static assets such as HTML, JS and CSS for the setting server. They are written with [Elm](http://elm-lang.org/), and
provided within the repo. You should set the static directory path with the `-s/--static` CLI option.

- Hackage - wai-app-static: https://hackage.haskell.org/package/wai-app-static

## Project Status

It's under development. Unimplemented parts are marked with an Umi face (<img height='20' src='https://cloud.githubusercontent.com/assets/1013641/19618427/2e499416-9885-11e6-9e27-ee26883ef360.jpg'>).