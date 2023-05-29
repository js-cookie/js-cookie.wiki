Test http server:
```js
// server.mjs
import http from 'http'

const host = 'localhost'
const port = 3000

http
  .createServer((req, res) => {
    if (req.url.endsWith('/test')) {
      res.setHeader('Set-Cookie', 'foo=nested; Path=/test; Max-Age=3600')
    } else {
      res.setHeader('Set-Cookie', 'foo=top; Path=/; Max-Age=3600')
    }
    res.writeHead(200)
    res.end('<p>Hello</p>')
  })
  .listen(port, host, () => {
    console.log(`Server is running on http://${host}:${port}`)
  })
```

In the browser visit `/`, and `/test`.

Cookie string:

| Browser               | `document.cookie`     |
|-----------------------|-----------------------|
| Firefox 109.0.1       | `foo=nested; foo=top` |
| Chrome 113.0.5672.126 | `foo=nested; foo=top` |
| Safari 16.4           | `foo=nested; foo=top` |
