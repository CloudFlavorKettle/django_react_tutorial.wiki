```bash
WARNING in DefinePlugin
Conflicting values for 'process.env.NODE_ENV'
```
오류가 떠서 살펴 봤으나, 어디가 문제인지 찾지 못했다.

```javascript
const path = require("path");
const webpack = require("webpack");

module.exports = {
  entry: "./src/index.js",
  output: {
    path: path.resolve(__dirname, "./static/frontend"),
    filename: "[name].js",
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
        },
      },
    ],
  },
  optimization: {
    minimize: true,
  },
  plugins: [
    new webpack.DefinePlugin({
        'process.env.NODE_ENV' : JSON.stringify('production')
    })
  ]
};
```


결국 파이참의 도움으로 아래와 같이 수정했다.


```javascript
const path = require("path");
const {DefinePlugin} = require("webpack");

module.exports = {
  entry: "./src/index.js",
  output: {
    path: path.resolve(__dirname, "./static/frontend"),
    filename: "[name].js",
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
        },
      },
    ],
  },
  optimization: {
    minimize: true,
  },
  plugins: [
    new DefinePlugin({
  'process.env.NODE_ENV': JSON.stringify('development')
    })
  ]
};
```