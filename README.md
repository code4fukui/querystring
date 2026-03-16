# querystring
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

A lightweight querystring library for Deno.

## Features

- Parse and stringify query strings
- Decode and encode query strings
- Escape and unescape query string values

## Usage

To use the `querystring` module, import it in your Deno script:

```javascript
import { querystring } from './querystring.js';
```

Then, you can use the following methods:

- `querystring.parse(str, seq = "&", eq = "=", options)`: Parse a query string into an object.
- `querystring.decode(str, seq, eq, options)`: Alias for `querystring.parse()`.
- `querystring.stringify(obj, sep, eq, options)`: Convert an object to a query string.
- `querystring.encode(obj, sep, eq, options)`: Alias for `querystring.stringify()`.
- `querystring.escape(str)`: Encode a string for use in a URL.
- `querystring.unescape(str)`: Decode a string encoded for a URL.

## License
This project is licensed under the [MIT License](LICENSE).
