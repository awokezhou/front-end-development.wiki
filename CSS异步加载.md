## 概述
对于前端优化，可以在很多方面展开工作，这里记录其中一种方法，CSS异步加载

## CSS阻塞渲染
为什么要进行CSS的异步加载，源于CSS阻塞渲染问题
```html
<head>
  <link rel="stylesheet" href="xxx.css">
</head>
<body>
  …content…
</body>
```
浏览器在加载页面时，遇到`<link rel="stylesheet" href="xxx.css">`这样的CSS文件标签，会停止DOM树的渲染，开始加载和解析CSS文件

## 新的方式


## 参考链接
[The future of loading CSS](https://jakearchibald.com/2016/link-in-body/)

[Optimize CSS Delivery](https://developers.google.com/speed/docs/insights/OptimizeCSSDelivery)
