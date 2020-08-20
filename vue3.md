vue3目前还是RC版本，但已经稳定了，我就来尝下鲜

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

# 安装vue3
最新的版本是3.0.0-rc.6

先安装nodejs，在[nodejs](https://nodejs.org/en/) 上下载最细版本，按照提示安装

