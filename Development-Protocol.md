**This page contains unstructured, development-related notes in chronological order**

***
## CouchDB #
* CouchDB 2.1 installed
* Open Fauxton http://localhost:5984
* Run Setup (http://localhost:5984/_utils#setup), configure single node setup, admin account and binding to 127.0.0.1

***
## Current Dependencies #
* [Thumbnailator - thumbnail generation library](https://github.com/coobird/thumbnailator)
* [Unirest - Lightweight HTTP Request Client Library](https://github.com/Mashape/unirest-java)
* [Apache Commons CLI](https://commons.apache.org/proper/commons-cli/)
* [Jackson - ObjectMapper](https://github.com/FasterXML/jackson-databind)
* [JSON](https://github.com/stleary/JSON-java/)
* [Apache Log4j](https://logging.apache.org/log4j/2.x/)

***
## Visual Studio Code #
* 64 bit version installed (1.16)
* Proxy: set environment variables HTTP_PROXY/HTTPS_PROXY
* User setting: `files.autoSave = afterDelay`

***
## Node.js #
* Installed version 6.11 LTS

### NPM #
* Proxy: `npm config set proxy/https-proxy`
* global vs. local: `--global/-g`
* `npm install`
* `npm list`
* `npm uninstall`
* `npm outdated`
* `npm update`
* `npm cache clean`

***
## Typescript #
* `npm install typescript -g`
* `tsconfig.json`: `{ "compilerOptions": { "target": "es5", "module": "commonjs", "sourceMap": true } }`  
use include/exclude attribute to make it faster!
* VS code downloads TypeScript type declaration files automatically
