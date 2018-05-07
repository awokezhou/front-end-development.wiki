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
```html
<head>
  <script>
    // https://github.com/filamentgroup/loadCSS
    !function(e){"use strict"
    var n=function(n,t,o){function i(e){return f.body?e():void setTimeout(function(){i(e)})}var d,r,a,l,f=e.document,s=f.createElement("link"),u=o||"all"
    return t?d=t:(r=(f.body||f.getElementsByTagName("head")[0]).childNodes,d=r[r.length-1]),a=f.styleSheets,s.rel="stylesheet",s.href=n,s.media="only x",i(function(){d.parentNode.insertBefore(s,t?d:d.nextSibling)}),l=function(e){for(var n=s.href,t=a.length;t--;)if(a[t].href===n)return e()
    setTimeout(function(){l(e)})},s.addEventListener&&s.addEventListener("load",function(){this.media=u}),s.onloadcssdefined=l,l(function(){s.media!==u&&(s.media=u)}),s}
    "undefined"!=typeof exports?exports.loadCSS=n:e.loadCSS=n}("undefined"!=typeof global?global:this)
  </script>
  <style>
    /* The styles for the site header, plus: */
    .main-article,
    .comments,
    .about-me,
    footer {
      display: none;
    }
  </style>
  <script>
    loadCSS("/the-rest-of-the-styles.css");
  </script>
</head>
<body>
</body>
```
以上代码中，首先使用一个内联样式来初始化，然后使用javascript异步加载CSS样式文件，这样可以让用户更加快速的看到页面的反应

但是这种方法仍然有些不足之处

* 需要一个小的javascript库。WebKit内核的浏览器，在使用javascript加载CSS文件时，也会阻塞
* CSS需要固定的两次加载，如果CSS样式文件不是一个而是多个，初始的内联样式变得很多，复杂

## 更好的方式
```html
<head>
</head>
<body>
  <!-- HTTP/2 push this resource, or inline it, whichever's faster -->
  <link rel="stylesheet" href="/site-header.css">
  <header>…</header>

  <link rel="stylesheet" href="/article.css">
  <main>…</main>

  <link rel="stylesheet" href="/comment.css">
  <section class="comments">…</section>

  <link rel="stylesheet" href="/about-me.css">
  <section class="about-me">…</section>

  <link rel="stylesheet" href="/site-footer.css">
  <footer>…</footer>
</body>
```
以上代码展示了另一种异步加载的方案，对于每一个`<link rel="stylesheet" href="xxx.css">`，允许它阻塞部分页面的渲染，但在其之前进行的页面渲染不会受到阻塞

比如说，当前页面的site-header, article, 和footer CSS文件都已经加载，而其余的页面并没有被加载，此时：

* header标签已经渲染
* main标签已经渲染
* comments没有渲染完成，因为common.css还没加载
* about-me没有渲染完成，因为common.css还没加载
* footer标签没有渲染完成，即便是footer css已经加载，但是因为common.css还没加载

这样可以使得页面部分呈现

## 参考链接
[The future of loading CSS](https://jakearchibald.com/2016/link-in-body/)

[Optimize CSS Delivery](https://developers.google.com/speed/docs/insights/OptimizeCSSDelivery)
