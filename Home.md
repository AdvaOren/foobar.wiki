# **Welcome to the foobar wiki!**

In this project, we have developed a Facebook-like application within a client-server environment.

For the client-side implementation, we utilized React.js along with HTML and CSS languages.

The client environment communicates with a Node.js server, which in turn interacts with another C++ server. This C++ server is responsible for validating the links embedded within the text of a post to determine if they are potentially malicious.

Below, we will provide detailed instructions for installing and running the program.

## Repositories

- **Web Code**: [foobar_WEB](https://github.com/AdvaOren/foobar_WEB.git)
- **C++ BloomFilter**: [foobar_BloomFilter](https://github.com/AdvaOren/foobar_BloomFilter.git)
- **Server Code**: This repository contains the server code.

## Installation and Running Instructions

Make sure you have MongoDB installed on your computer. In Linux it is necessary to run the following mongo command:

<code>sudo systemctl start mongod</code>

### **install c++ server**

<code> https://github.com/AdvaOren/foobar_DT.git </code>

<code> git checkout phase4_Branch </code>

<code>cd src</code>

<code>cmake -S . -B build</code>

<code>cmake --build build</code>

<code>./build/project_main</code>

He is currently awaiting further information.

### **Node.js server**

<code> git clone  https://github.com/AdvaOren/foobar_DAT_server.git </code>

<code> git checkout phase4 </code>

<code> npm i </code>

<code>npm i custom-env</code>

After running Bloom filter this server can be run by the command

<code> NODE_ENV=local node app.js </code>

The server assumes that Mongo Dibi is installed and connects to Mongo with the following connection string:

'mongodb://localhost:27017/test_database'

Therefore, it should be the connection string on the mongo of the one running the server.

### **client side**

### WEB

<code> git clone https://github.com/AdvaOren/foobar_DT_WEB.git </code>

<code> git checkout phase4 </code>

<code> npm i </code>

<code> npm install eslint jest --save-dev </code>

<code> npm install eslint-plugin-jest --save-dev </code>

add "jest" to "plugins" in .eslintrc file:

"plugins": [ "jest", "@typescript-eslint", "react" ]

<code> npm start </code>

### Android

In order to run this part of the application on Android: the files must be downloaded and run on Android Studio,

(Open Android Studio, select File->open and navigate to the project folder).

<code> git clone https://github.com/AdvaOren/foobar_DT_android.git </code>

<code> cd foobar_DT_android </code>

<code> git checkout phase4 </code>

**Now the program is running and you can start enjoying our Facebook!**

