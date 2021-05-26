This page documents the usage of the Client. 

## Why use the Client ?
The client manages its access tokens by itself. Once expired it fetches a new one. This way you don't have to worry about tokens expiring. And you don't have to keep them to make requests since the client passes it to all method requiring it. Now regarding the API requests: the client handles for you types conversion. For instance, if you want to analyze a file using the raw API methods you first need to read the file and make it into a ReadableStream, whereas the client will accept a path as argument and will do the conversion for you. (+ more handy features to come).


## Initializing a client
To initialize a client, you only need an API key.

### Example
```js
const intezer = require('intezer-js');
const myClient = new intezer.Client('# API Key #');

// Or you can do this

const myClient = new require('intezer-js').Client('# API Key #');
```

## Properties

These are the properties of the Client class.

| Property     | Return Type     | Description |
| ------------ | --------------- | ----------- |
| token        | TokenManager    | Access the TokenManager's properties and functions. |
| analysis     | AnalysisManager | Access the AnalysisManager's properties and functions. |

## Methods

These are the methods of the Client class.
 

### static Client.hash(str)
> Hash a given string using SHA-256.
> 
> | Parameter    | Type     | Description |
> | ------------ | -------  | ----------- |
> | str          | String   | The string to hash. |
> 
> #### Returns: String 


### Example
```js
const intezer = require('intezer-js');

const hash = intezer.Client.hash('Are we cool yet ?'); // afc1101a467165ab9f55aff7996785a48f7c2504219d409b0b9043514b8d609f
```


### static Client.hashFile(filePath)
> Hash a given file from a path.
> 
> | Parameter    | Type     | Description |
> | ------------ | -------  | ----------- |
> | filePath     | String   | The file's path. |
> 
> #### Returns: String 


### Example
```js
const intezer = require('intezer-js');

const hash = intezer.Client.hashFile(test.exe'); // 91bc7679f945119a4bea43547d8f5ca26833b22c7c614441978000c3e4a247f7
```

### Client.analyze(file, ...options)
> Shorthand for Client.analysis.analyze(...) wich accepts a file path instead of a ReadableStream.
> 
> | Parameter    | Type     | Description |
> | ------------ | -------  | ----------- |
> | file         | String/Stream   | The file's path or a ReadableStream. |
> | ...options   | Any* | Analysis options (More documention to-do) |
> 
> #### Returns: String -  The analysis URL.

### Example
```js
const intezer = require('intezer-js');
const client = new intezer.Client('# API Key #');

// ...

const resultURL = await client.analyze(test.exe'); 
```




