Test http server:
```js
// server.mjs
import http from 'http'

const host = 'localhost'
const port = 3000

http
  .createServer((req, res) => {
    if (req.url.endsWith('/test')) {
      res.setHeader('Set-Cookie', 'foo=nested; Path=/test')
    } else {
      res.setHeader('Set-Cookie', 'foo=top; Path=/')
    }
    res.writeHead(200)
    res.end('<p><a href="/test">Go to /test</a></p><p id="cookie-p"></p><script>document.getElementById("cookie-p").innerText = document.cookie;</script>')
  })
  .listen(port, host, () => {
    console.log(`Server is running on http://${host}:${port}`)
  })
```

In the browser visit `/`, and `/test`.

Cookie string:

| Browser                           | `document.cookie`     |
|-----------------------------------|-----------------------|
| Firefox 109.0.1                   | `foo=nested; foo=top` |
| Chrome 113.0.5672.126             | `foo=nested; foo=top` |
| Safari 16.4                       | `foo=nested; foo=top` |
| Edge 125.0.2535.67                | `foo=nested; foo=top` |
| Opera One 110.0.5130.49           | `foo=nested; foo=top` |
| Chrome for Android 125.0.6422.112 | `foo=nested; foo=top` |
| Opera Mobile 82.3.4342.79590      | `foo=nested; foo=top` |
| Opera Mini 81.0.2254.72209        | `foo=nested; foo=top` |
| Firefox for Android 126.0.1       | `foo=nested; foo=top` |