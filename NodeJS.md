
This tutorial will show you how you can call our APIs using nodejs.

Create a filename `hello.js` can copy the code below:

```javascript
const https = require('https');

https.get('https://treasurejsapi.herokuapp.com/api/v1/search?find=as', (resp) => {
  let data = '';

  // A chunk of data has been recieved.
  resp.on('data', (chunk) => {
    data += chunk;
  });

  // The whole response has been received. Print out the result.
  resp.on('end', () => {
    console.log(JSON.parse(data));
  });

}).on("error", (err) => {
  console.log("Error: " + err.message);
});
```

## OUTPUT

For output run the code from the terminal `node hello.js` and you will get the below output

```javascript
[ 
   { 
       description: 'Official React bindings for Redux',
       docs: 'http://caolan.github.io/async/docs.html',
       github: 'https://github.com/caolan/async',
       name: 'ASYNC',
       other: [],
       website: 'http://caolan.github.io/async/' 
   },
   { 
       description: 'astroturf lets you write CSS in your JavaScript files without adding any runtime layer, and with your existing CSS processing pipeline.',
       docs: '',
       github: 'https://github.com/4Catalyzer/astroturf',
       name: 'ASTROTURF',
       other: [],
       website: '' 
   } 
]
``` 