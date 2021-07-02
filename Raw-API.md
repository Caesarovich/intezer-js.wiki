The raw API methods are accessible via the `intezer.raw` property.

## raw.getAccessToken(apiKey)
> 
> In order to use the API, you must first fetch an access token. It is valid 10 hours.
> 
> | Parameters | Type                | Optional  |
> | ---------  | ------------------- | --------- |
> | apiKey     | String              | False     |
> 
> #### Returns: Promise\<String\>  Access Token

### Example
```js
const intezer = require('intezer-js');

// ...

let token = await intezer.raw.getAccessToken('#API Key#');
```


## raw.analyze(accessToken, fileStream, codeItemType, disableDynamicExecution, disableStaticExtraction)
> 
> Post a file for analysis.
> 
> | Parameters   | Type           | Optional | Description |
> | ---------    | ------         | -------- | ----------- |
> | accessToken  | String         | False    | A valid API Access token. Use [`raw.getAccessToken`](#rawgetaccesstokenapikey) to get one. |
> | fileHash     | ReadableStream | False    | The file's buffer |
> | codeItemType | String         | True     | The type of the binary file uploaded, can be either 'file' or 'memory_module'. |
> | disableDynamicExecution | Bool | True | Disable Intezer Analyze's Dynamic Execution process. |
> | disableStaticExtraction | Bool | True | Disable Intezer Analyze's Static Extraction process. |
> 
> #### Returns: Promise\<String\>  Result URL

### Example
```js
const intezer = require('intezer-js');
const fs = require('fs');

// ...

const fileStream = fs.createReadStream('file.exe');  

const resultURL = await intezer.raw.analyze('#Access Token#', fileStream, 'file', false, false);
```


## raw.getFile(accessToken, fileHash)
> 
> Retrieve a file's information from the API.
> 
> | Parameters   | Type   | Optional | Description |
> | ---------    | ------ | -------- | ----------- |
> | accessToken  | String | False    | A valid API Access token. Use [`raw.getAccessToken`](#rawgetaccesstokenapikey) to get one. |
> | fileHash     | String | False    | The file's SHA256, SHA1 or MD5 hash. |
> 
> #### Returns: Promise\<Object\>  File Data

### Example
```js
const intezer = require('intezer-js');

// ...

const hash = intezer.Client.hashFile('file.exe');  // This is a static method you can use without making a client.

const fileData = await intezer.raw.getAccessToken('#Access Token#', hash);
```


## raw.getAnalysis(accessToken, id)
> 
> Retrieve an analysis using the API.
> 
> | Parameters  | Type   | Optional | Description |
> | ----------- | ------ | -------- | ----------- |
> | accessToken | String | False    | A valid API Access token. Use [`raw.getAccessToken`](#rawgetaccesstokenapikey) to get one. |
> | id          | String | False    | An analysis ID. Can be retrieved using [`raw.getFile`](#rawgetfileaccesstoken-filehash)            |
> 
> #### Returns: Promise\<Object\>  Analysis Data

### Example
```js
const intezer = require('intezer-js');

// ...

const analysisData = await intezer.raw.getAnalysis('#Access Token#', 'c5e2d1a4-2277-4bcd-839a-19dff91eb112');
```
## raw.getSubAnalyses(accessToken, id)
> 
> Retrieve sub-analyses using the API.
> 
> | Parameters   | Type   | Optional | Description |
> | ---------    | -------| -------- | ----------- |
> | accessToken  | String | False    | A valid API Access token. Use [`raw.getAccessToken`](#rawgetaccesstokenapikey) to get one. |
> | id           | String | False    | An analysis ID. Can be retrieved using [`raw.getFile`](#rawgetfileaccesstoken-filehash) |        
> 
> #### Returns: Promise\<Array\<Object\>\>  Sub-analyses.

### Example
```js
const intezer = require('intezer-js');

// ...

const subAnalysesData = await intezer.raw.getSubAnalyses('#Access Token#', 'c5e2d1a4-2277-4bcd-839a-19dff91eb112');
```

## raw.getAccountRelatedSamples(accessToken, id, subId)
> 
> Retrieve account related samples using the API.
> 
> | Parameters   | Type   | Optional | Description |
> | ---------    | -------| -------- | ----------- |
> | accessToken  | String | False    | A valid API Access token. Use [`raw.getAccessToken`](#rawgetaccesstokenapikey) to get one. |
> | id           | String | False    | An analysis ID. Can be retrieved using [`raw.getFile`](#rawgetfileaccesstoken-filehash) |
> | subId        | String | False    | The sub-analysis id. |           
> 
> #### Returns: Promise\<Object\>  Account related samples data

### Example
```js
const intezer = require('intezer-js');

// ...

const accountRelatedSamplesData = await intezer.raw.getAccountRelatedSamples('#Access Token#', 'c5e2d1a4-2277-4bcd-839a-19dff91eb112', '2af8687d-089a-43b9-bd09-1ceb9d58cbff');
```

## raw.getMetadata(accessToken, id, subId)
> 
> Retrieve metadata sub-analysis using the API.
> 
> | Parameters   | Type   | Optional | Description |
> | ---------    | -------| -------- | ----------- |
> | accessToken  | String | False    | A valid API Access token. Use [`raw.getAccessToken`](#rawgetaccesstokenapikey) to get one. |
> | id           | String | False    | An analysis ID. Can be retrieved using [`raw.getFile`](#rawgetfileaccesstoken-filehash) |
> | subId        | String | False    | The sub-analysis id. |           
> 
> #### Returns: Promise\<Object\>  Sub-analysis metadata

### Example
```js
const intezer = require('intezer-js');

// ...

const metadata = await intezer.raw.getMetadata('#Access Token#', 'c5e2d1a4-2277-4bcd-839a-19dff91eb112', '2af8687d-089a-43b9-bd09-1ceb9d58cbff');
```


## raw.getCodeReuse(accessToken, id, subId)
> 
> Retrieve code-reuse sub-analysis using the API.
> 
> | Parameters   | Type   | Optional | Description |
> | ---------    | -------| -------- | ----------- |
> | accessToken  | String | False    | A valid API Access token. Use [`raw.getAccessToken`](#rawgetaccesstokenapikey) to get one. |
> | id           | String | False    | An analysis ID. Can be retrieved using [`raw.getFile`](#rawgetfileaccesstoken-filehash) |
> | subId        | String | False    | The sub-analysis id. |           
> 
> #### Returns: Promise\<Object\>  Sub-analysis code-reuse data

### Example
```js
const intezer = require('intezer-js');

// ...

const metadata = await intezer.raw.getCodeReuse('#Access Token#', 'c5e2d1a4-2277-4bcd-839a-19dff91eb112', '2af8687d-089a-43b9-bd09-1ceb9d58cbff');
```


## raw.getFamilyRelatedFiles(accessToken, id, subId, familyId)
> 
> Retrieve code-reuse sub-analysis family related files using the API. This section needs further documentation !
> 
> | Parameters   | Type   | Optional | Description |
> | ---------    | -------| -------- | ----------- |
> | accessToken  | String | False    | A valid API Access token. Use [`raw.getAccessToken`](#rawgetaccesstokenapikey) to get one. |
> | id           | String | False    | An analysis ID. Can be retrieved using [`raw.getFile`](#rawgetfileaccesstoken-filehash) |
> | subId        | String | False    | The sub-analysis id. |           
> | familyId     | String | False    | The code family id. |
> 
> #### Returns: Promise\<Array\>  Sub-analysis code-reuse family files

### Example
```js
const intezer = require('intezer-js');

// ...

const metadata = await intezer.raw.getFamilyRelatedFiles('#Access Token#', 'c5e2d1a4-2277-4bcd-839a-19dff91eb112', '2af8687d-089a-43b9-bd09-1ceb9d58cbff', '#Family ID#);
```
