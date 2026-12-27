# serve-buffer

**Serve a [`Buffer`](https://nodejs.org/api/buffer.html#buffer_class_buffer) via HTTP, with [`Range`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Range), [conditional `GET`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/If-None-Match) and [GZip](https://developer.mozilla.org/en-US/docs/Glossary/GZip_compression)/[Brotli](https://developer.mozilla.org/en-US/docs/Glossary/brotli_compression)/[Zstandard](https://developer.mozilla.org/en-US/docs/Glossary/Zstandard_compression) compression support.**

[![npm version](https://img.shields.io/npm/v/serve-buffer.svg)](https://www.npmjs.com/package/serve-buffer)
![ISC-licensed](https://img.shields.io/github/license/derhuerst/serve-buffer.svg)
![minimum Node.js version](https://img.shields.io/node/v/serve-buffer.svg)
[![support me via GitHub Sponsors](https://img.shields.io/badge/support%20me-donate-fa7664.svg)](https://github.com/sponsors/derhuerst)
[![chat with me via Matrix](https://img.shields.io/badge/chat%20with%20me-via%20Matrix-000000.svg)](https://matrix.to/#/@derhuerst:matrix.org)

*Note:* If you want to serve *files* with support for `Range`, conditional `GET` and compression, use [`send`](https://github.com/pillarjs/send). If you want to serve an entire directory of files, use [`serve-static`](https://github.com/expressjs/serve-static).

There is a surprising number of difficult-to-understand corner cases in the HTTP RFCs. I [tried my best](lib/serve-buffer.js) here, so that others don't have to write quick-and-dirty (which in the HTTP realm usually means slightly wrong) implementations. This library supports the following request headers:

- [`Accept-Encoding`](https://datatracker.ietf.org/doc/html/rfc7231#section-5.3.4)
- [`Range`](https://datatracker.ietf.org/doc/html/rfc7233#section-3.1) & [`If-Range`](https://datatracker.ietf.org/doc/html/rfc7233#section-3.2)
- [`If-None-Match`](https://datatracker.ietf.org/doc/html/rfc7232#section-3.2)/[`If-Match`](https://datatracker.ietf.org/doc/html/rfc7232#section-3.1) & [`If-Modified-Since`](https://datatracker.ietf.org/doc/html/rfc7232#section-3.3)/[`If-Unmodified-Since`](https://datatracker.ietf.org/doc/html/rfc7232#section-3.4)


## Installation

```shell
npm install serve-buffer
```


## Usage

```js
const express = require('express')
const serveBuffer = require('serve-buffer')

const app = express()

let data = Buffer.from('a lot of data here…', 'utf8')
app.use('/data', (req, res) => {
	serveBuffer(req, res, data)
})

// change buffer later
data = Buffer.from('entirely different buffer', 'utf8')
```

### allow caching via `timeModified` & `etag`

```js
const computeEtag = require('etag')

let data = Buffer.from('a lot of data here…', 'utf8')
let timeModified = new Date()
let etag = computeEtag(data)

app.use('/data', (req, res) => {
	serveBuffer(req, res, data, {timeModified, etag})
})

// change buffer later
data = Buffer.from('entirely different buffer', 'utf8')
timeModified = new Date()
etag = computeEtag(data)
```

### serve compressed data

Serving compressed data reduces the amount of transferred data at the cost of higher CPU load, so it is usually worth it if your data rarely changes, or if you have slowly connected (or a lot of) consumers.

If `buf` is reasonably small (<=10mb for GZip, <= 512kb for Brotli, <=10mb for Zstandard), `serve-buffer` will compress it by default. If you don't want this, pass `opt.gzip: false`/`opt.brotliCompress: false`/`opt.zstdCompress: false`; Instead, you can also customise the size limits via `opt.gzipMaxSize`/`opt.brotliCompressMaxSize`/`opt.zstdCompressMaxSize`.

If you *never mutate* the buffer(s) that you pass into `serveBuffer`, you can tell it to *cache* each buffer's compressed version as long as the instance exists (using a [`WeakMap`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)) by passing `opt.unmutatedBuffers: true`:

```js
const data = Buffer.from('a lot of data here…', 'utf8')
const timeModified = new Date()
const etag = computeEtag(data)

app.use('/data', (req, res) => {
	serveBuffer(req, res, data, {
		timeModified,
		etag,
		// Only do this if you never mutate `data`!
		unmutatedBuffers: true,
	})
})
```


## API

```js
async serveBuffer(req, res, buf, opt = {})
```

`opt` overrides the default config, which looks like this:

```js
{
	contentType: 'application/octet-stream',
	timeModified: new Date(),
	etag: null,
	getETag: null, // or an async function receiving the selected Buffer

	gzip: true, // or `false` or `async (buf) => ({compressedBuffer, compressedEtag})`
	gzipMaxSize: 10 * 1024 * 1024, // 10mb
	brotliCompress: true, // or `false` or `async (buf) => ({compressedBuffer, compressedEtag})`
	brotliCompressMaxSize: 512 * 1024, // 512kb
	zstdCompress: true, // or `false` or `async (buf) => ({compressedBuffer, compressedEtag})`
	zstdCompressMaxSize: 10 * 1024 * 1024, // 10mb
	// Cache compressed bytes and their built-in ETags while the input Buffer exists.
	// Enable only if the Buffer never changes.
	unmutatedBuffers: false,

	cacheControl: true, // send cache-control header?
	maxAge: 0, // for cache-control, in milliseconds
	immutable: false, // for cache-control

	// hook functions for observing or modifying serve-buffer's behavior
	beforeSend: (req, res, body, opt, negotiatedState) => {},
}
```

### Asynchronous ETags

Pass `getETag` to delegate tag computation, for example to a worker pool.
It receives the complete Buffer after content negotiation, before conditional
requests and byte ranges are evaluated. Treat this Buffer as read-only. When
using a worker, avoid transferring its underlying ArrayBuffer because the
response still needs those bytes. Return a quoted ETag string or `null` to omit
the tag. A rejected promise rejects `serveBuffer()`.

An explicit `etag` takes precedence for the original Buffer. A custom compressor
can supply its own `compressedEtag` for the encoded Buffer. Otherwise, when
`getETag` is set, the built-in compressors skip their synchronous ETag calculation.
The result of `getETag` is never cached, even with `unmutatedBuffers`.


## Related

- [`send-stream`](https://github.com/nicolashenry/send-stream) – Streaming file server with Range and conditional-GET support from file system or other streaming sources. (Very similar to `serve-buffer`.)
- [`send`](https://github.com/pillarjs/send) – Streaming static file server with Range and conditional-GET support
- [`http-file-response`](https://github.com/mafintosh/http-file-response) – Send a file back as a HTTP response with support for range queries etc.


## Contributing

If you have a question or need support using `serve-buffer`, please double-check your code and setup first. If you think you have found a bug or want to propose a feature, use [the issues page](https://github.com/derhuerst/serve-buffer/issues).
