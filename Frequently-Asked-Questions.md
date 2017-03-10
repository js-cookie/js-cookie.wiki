Reference version: [2.0.4](https://github.com/js-cookie/js-cookie/tree/v2.0.4)

## How to make the cookie expire in less than a day?

JavaScript Cookie supports a [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) instance to be passed in the [expires attribute](https://github.com/js-cookie/js-cookie/tree/v2.0.4#expires). That provides a lot of flexibility since a [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) instance can specify any moment in time.

Take for example, when you want the cookie to expire 15 minutes from now:

```javascript
var inFifteenMinutes = new Date(new Date().getTime() + 15 * 60 * 1000);
Cookies.set('foo', 'bar', {
    expires: inFifteenMinutes
});
```

Also, you can specify fractions to expire in half a day (12 hours):

```javascript
var inHalfADay = 0.5;
Cookies.set('foo', 'bar', {
    expires: inHalfADay
});
```

Or in 30 minutes:

```javascript
var in30Minutes = 1/48;
Cookies.set('foo', 'bar', {
    expires: in30Minutes
});
```