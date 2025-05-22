[`Cookie`](https://github.com/do-/tin-cookie-jar/blob/main/lib/Cookie.js) is a class representing data from a single [`Set-Cookie`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1) HTTP response header necessary to build subsequent [`Cookie`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.2) HTTP request headers.

# Properties
|Name|Type|Description|
|-|-|-|
|`src`|`string`|The source for this cookie; the unique argument to constructor; must be a [`Set-Cookie`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1) value|