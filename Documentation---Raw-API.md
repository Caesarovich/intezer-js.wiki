The raw API methods are accessible via the `intezer.raw` property.

#### raw.getAccessToken

In order to use the API, you must first fetch an access token. It is valid 10 hours.

```js
const intezer = require('intezer-js');

// ...

let token = await intezer.raw.getAccessToken('#API Key#');
```
