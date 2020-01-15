Notes to self on future development

# Pluggable URL rewriters

* Will need a couple of pre-flight methods to determine if a url should be proxied and to handle 404's (maybe those can be one in the same?)
* Will need to provide rewrite logic to other parts of the proxy such as the actual url-rewriter
  * Logic will need to be serializable for eventual client script support
* Will need to provide domain and path logic to cookies

## Path-based
Current implementation, just needs to be de-coupled from existing code

## Subdomain + Path based
Move the domain portion of the url into the subdomain, optionally drop the path prefix.

## Base64
Like path-based, but obscured


# Websocket support
The proxy should recognize websocket requests and transparently forward the data


# Client script
Inject a script at the top of the page that will wrap XMLHttpRequest, fetch, WebSockets, etc to ensure the urls go through the proxy.

This will require a serializeable url rewriter (or, I suppose, an API)

WebSockets and absolute paths may need to have their protocol changed to mach whatever the proxy supports

postMessage could be wrapped to send messages to "*", and wrap them in something to identify what the originating domain should be (?)

# Proxy srcset attribute