Notes to self on future development

# Pluggable URL rewriters

* To allow base64 encoding and the like
* Will need a couple of pre-flight methods to determine if a url should be proxied and to handle 404's (maybe those can be one in the same?)
* Will need to provide rewrite logic to other parts of the proxy such as the actual url-rewriter
  * Logic will need to be serializable for eventual client script support
* Will need to provide domain and path logic to cookies

## Path-based
Current implementation, just needs to be de-coupled from existing code

## Subdomain + Path based
Move the domain portion of the url into the subdomain, optionally drop the path prefix.

Will need to either force HTTP (and perhaps use a querystring to request HTTPS at the destination) or else needs an HTTPS wildcard certificate and some kind of escaping for dots in URLs.

Simple escaping: convert `-` to `--`, convert `.` to `-`. Relatively pretty urls, but may break on subdomains that have dashes at the beginning or end. Also, need to be careful about xn--* punnycode domains. Maybe de-punnycode everything first?

## Base64
Like path-based, but obscured ([#141](https://github.com/nfriedly/node-unblocker/issues/141))


# Websocket support
The proxy should recognize websocket requests and transparently forward the data. ([#118](https://github.com/nfriedly/node-unblocker/issues/118))

Work-in-progress at https://github.com/nfriedly/node-unblocker/pull/137


# Client script
Inject a script at the top of the page that will wrap XMLHttpRequest, fetch, WebSockets ([#118](https://github.com/nfriedly/node-unblocker/issues/118)), history ([#47](https://github.com/nfriedly/node-unblocker/issues/47)), etc to ensure the urls go through the proxy.

This will require a serializeable url rewriter (or, I suppose, an API)

WebSockets and absolute paths may need to have their protocol changed to mach whatever the proxy supports

postMessage could be wrapped to send messages to "*", and wrap them in something to identify what the originating domain should be (?)

pushState/popState could be wrapped for anything with a path-prefix

window.location cannot be wrapped :/

# Proxy srcset attribute