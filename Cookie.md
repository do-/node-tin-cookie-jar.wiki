[`Cookie`](https://github.com/do-/tin-cookie-jar/blob/main/lib/Cookie.js) is a class representing data from a single [`Set-Cookie`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1) HTTP response header necessary to build subsequent [`Cookie`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.2) HTTP request headers.

```js
const {Cookie} = require ('tin-cookie-jar')
const res = await fetch (/*...*/)

const cookies = res.getSetCookie ()
  .map (src => new Cookie (src))

const cookieHeader = cookies
  .filter (c => c.match (myUrl))
    .map (c => c.pair)
      .join ('; ')
```
# Constructor
```js
const cookie = new Cookie ('sid=123; Secure; HttpOnly')
```
The only parameter is the source text (stored as the `src` property): a [`Set-Cookie`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1) HTTP header value.

# Properties
|Name|Type|Description|Notes
|-|-|-|-|
|`domain`|`string`|[The `Domain` attribute](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.3)|  |
|`expires`|`number`| `ms` since epoch to expiry |[`Expires`](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.1) / [`Max-Age`](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.2)|
|<a name=is_expired>`isExpired`</a>|`boolean`| Whether this cookie is to delete | past `expires` or empty `value` |
|`name`|`string`|The [`cookie-name`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1.1)| |
|`pair`|`string`|The [`cookie-pair`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1.1), unparsed | to be copied in `Cookie` headers as is |
|`path`|`string`|[The `Path` attribute](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.4)|  |
|`secure`|`boolean`|[The `Secure` attribute](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.5)|  |
|`src`|`string`|The source for this cookie: a [`Set-Cookie`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1) value| constructor argument |
|`value`|`string`|The decoded value | calculated based on `pair`

# Methods
## Public
### `equals (oldValue)`
For a given `oldValue` (supposed to be a `Cookie` instance with the same name) returns a `boolean` indicating whether `kv` or `expires` properties differ. The purpose of this method is to detect changes to trigger necessary storage updates. Only the value and expiry moment are supposed to change for an existing cookie.

### `match (url)`
For a given `{protocol, origin, pathname}` object (normally, a [`URL`](https://nodejs.org/docs/latest/api/url.html)), returns a `boolean` indicating whether this cookie must be included in the `Cookie` header based on `domain`, `path` and `secure` attributes.

### `toString ()`
This method returns a string in the [`Set-Cookie`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1) format which, passed as an argument to `new Cookie (...)`, will produce an instance with the same content. This method is not for forming `Set-Cookie` headers to send (as, in general, `tin-cookie-jar` is a client side library), only for storing `Cookie` class instances. The result is not guaranteed to be equal to the original `src`:
* [`Max-Age`](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.2) is converted to [`Expires`](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.1);
* unneeded options (e. g. [`HttpOnly`](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.6)) are lost;
* attributes order may change;
* character cases and spacing are normalized.

## Internal
### `parseAV (av)`
Parses a [`cookie-pair` / `cookie-av`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1.1), so a `src` fragment split by `';'`.

### `parseAV1 (av)`
Parses a [`cookie-av`](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1.1) without a `'='`, so consisting of the attribute name only.

### `setOption (name, value)`
For a known attribute `name`, sets the corresponding property `value`. Sets `domain` and `path` as is, converts `expires` and `max-age` to milliseconds since epoch, ignores all other.