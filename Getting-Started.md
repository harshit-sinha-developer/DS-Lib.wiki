## Usage

### Setting Up
#### In Browser
To use the Library in browser Download the [dist/dslib.js](https://github.com/harshit-sinha-developer/DS-Lib/blob/master/dist/dslib.js) file and include it into your scripts
```
<script src="dslib.js"></script>
```

#### Node.js
1. To use the Library in Node.js install the Library through npm
```
> npm install ds-lib --save
```
2. Include the library in your source code
```
var DsLib = require('ds-lib');
```

### Creating a new Data Structure
All the Data Structures are wrapped in DSLib namespace
Thus to create a new Data Structure an instance if the Data Structure can be created as follows -

```
var linkedList = new DsLib.LinkedList();
console.log(linkedList);
```