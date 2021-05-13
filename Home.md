Welcome to the asp wiki!

### Create project with below command
 > npm init
### added webpack 5 as dev dependencies 
 > npm i -D webpack webpack-cli webpack-dev-server html-webpack-plugin 
### add babel 7 as dev dependencies
>npm i -D @babel/core @babel/preset-env @babel/preset-react babel-loader file-loader css-loader style-loader
### add react 17 dependencies
>npm i react react-dom --save
### add .babelrc file  which will transpile our react code from jsx to regular js.
{
    "presets": [
        "@babel/preset-env",
        "@babel/preset-react"
    ]
} 

### add webpack.config.js file. webpack folder essentially runs in the node environment and not the browser. Therefore we can write vanilla js code here.

### add index.html and index.js  files 
### run the commands 
> npm run dev 
 

