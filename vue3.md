vue3目前还是RC版本，但已经稳定了，我就来尝下鲜

vue的核心理念就是双向绑定，将页面组件与一个数据绑定，当数据发生变化时，页面元素也随之变化。这样避免了像很早前端里操作dom。

# 直接引入js
如果只是使用vue3，初学者可以先不安装，而是直接引入js

`<script src="https://unpkg.com/vue@next"></script>`

就可以使用vue3了

为了方便，我直接在项目中新建了index.html来体验vue3

在fastapi中做静态文件绑定就可以访问index.html，具体参见[fastapi](https://github.com/iyuanfang/studypy/wiki/fastapi)



```
<div id="hello-vue" class="demo">
  {{ message }}
</div>

<script>
const HelloVueApp = {
  data() {
    return {
      message: 'Hello Vue!!!'
    }
  }
}

Vue.createApp(HelloVueApp).mount('#hello-vue')
</script>
```
如果我们fastapi还启动着，http://localhost/static/index.html 就可以看效果

页面展示Hello Vue!!!，说明vue3已经work了

这里HelloVueApp就是一个数据，其data方法返回message

然后通过`Vue.createApp(HelloVueApp).mount('#hello-vue')` 将它与id为'hello-vue' 的div绑定。

如果我们更新HelloVueApp ，div也会相应的更新。

# 安装vue3
最新的版本是3.0.0-rc.6

先安装nodejs，在[nodejs](https://nodejs.org/en/) 上下载最细版本，按照提示安装

