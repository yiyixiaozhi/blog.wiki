# Vue调试JS代码

VueDebug打开Webpack SourceMap

```
// build/webpack.dev.conf.js
module.exports = merge(baseWebpackConfig, {
//...
  devtool: '#cheap-module-eval-source-map',
//...
}
```



之后就可以在chrome浏览器进行debug js代码了。