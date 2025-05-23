[`CookieJar`](https://github.com/do-/node-tin-cookie-jar/blob/main/lib/CookieJar.js) is a class representing an [observable](https://nodejs.org/docs/latest/api/events.html), automatically storable collection of [`Cookie`](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie) instances. 

Its main purpose is to build [HTTP Cookie header](https://datatracker.ietf.org/doc/html/rfc6265#section-4.2) values based on previously received [Set-Cookie](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1)s.

```js
const os = require ('node:os')
const Path = require ('node:path')
const {CookieJar} = require ('tin-cookie-jar')

const cookieJar = new CookieJar ({
   path: Path.join (os.tmpdir (), 'myBotCookies.txt'),
// ttl:  10 // minutes
})

if (!cookieJar.get ('SESSIONID')) { // may be restored from file
  const authResult = await fetch (authUrl, authOptions)
  cookieJar.setCookies (authResult.headers.getSetCookie ())
}

const dataResult = await fetch (dataUrl, {
  headers: {
    cookie: this.cookieJar.getCookieHeader (dataUrl),
    //...
  },
  //...
})
```

# Constructor
```js
const cookieJar = new CookieJar ({
   path: Path.join (os.tmpdir (), 'myBotCookies.txt'),
// ttl:  10 // minutes
})
```
The only parameter is the bag of options having eponymous properties described below.

# Properties
|Name|Type|Description|Notes
|-|-|-|-|
|`idx`|`object`| Named collection of [`Cookie`](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie) instances |  |
|`isChanged`|`boolean`| Whether `idx` is out of sync with the file |  |
|`path`|`string`| The file path | Constructor option, mandatory |
|`ttl`|`number`| The file's time to live, in minutes | Constructor option, default `1` |

# Methods
## Public
### `clear ()`
Deletes all registered cookies from memory and the file from the disk.

### `delete (name)`
For a given `name`, deletes the corresponding cookie if it was registered. Otherwise, does nothing.

### `get (name)`
For a given `name`, returns the corresponding [Cookie](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie) instance, unless it's [expired](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie#is_expired).

Otherwise, cleans up `idx` and the file and returns `undefined`.

### `getCookieHeader (url)`
For a given `{protocol, origin, pathname}` object (normally, a [`URL`](https://nodejs.org/docs/latest/api/url.html)), returns the [HTTP Cookie header](https://datatracker.ietf.org/doc/html/rfc6265#section-4.2) value based on current content. If expired cookies were detected and deleted, updates the file.

### `setCookies (values)`
For a given [iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_generators) (e. g. an Array) of string [Set-Cookie](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1) `values`, creates a new [`Cookie`](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie) instance and stores it in `idx` using the `.name` as the key. `values` are processed sequentially, items with previously registered `name`s are overridden. If new cookies where added or [changes](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie#equals-oldvalue) were detected for existing ones, updates the file.

### `[Symbol.iterator]`
A [generator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_generators) yielding all registered non-[expired](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie#is_expired) [`Cookie`](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie) instances.

## Internal
### `load ()`
If the file at `path` exists and is not more than `ttl` minutes old, reads its content with `setCookies ()`. The stale file is deleted. This method is used internally by the constructor, API users don't need to call it.

### `parse (src)`
For a given `src` string, creates a new [`Cookie`](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie) instance and stores it in `idx` using the `.name` as the key. Previously registered `name`s are overridden. Used by `setCookies`.

### `reset ()`
Sets `isChanged` to `false`.

### `save (force=false)`
If `.isChanged` or `force` are true, rewrites the file at `path` with [serialized](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie#tostring-) non-[expired](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie#is_expired) [`Cookie`](https://github.com/do-/node-tin-cookie-jar/wiki/Cookie) instances joined with newlines (`'\n'`) or deletes it if no cookies are found. Otherwise, does nothing. Used internally by `clear`, `getCookieHeader` and `setCookies`, API users don't need to call it.

# Events
|Name|Description
|-|-|
|`insert`| An entry is added to `idx`
|`update`| An existing entry is overridden in `idx` with a new value
|`delete`| An entry is deleted from `idx`

In all cases, the cookie `name` is used as the payload. 

The handler installed by the constructor sets `isChanged` to `true` on any of these events.