# 什么是JSX
> It is called JSX, and it is a syntax extension to JavaScript.
JS的语法扩展

# 为什么需要JSX
> Instead of artificially separating technologies by putting markup and logic in separate files, React separates concerns with loosely coupled units called “components” that contain both. 
即React将逻辑(js)和标记(html)都放在了组件中来实现关注点分离，结果就是使用JSX来定义标记(html)

# 如何实现

*考虑如何实现往页面中插入如下一段html标记*

```html
<article>
  <h1 class="title"></h1>
  <p class="main"></p>
</article>
```

## vanilla js
```js
const articleFragment = document.createFragement()
```

