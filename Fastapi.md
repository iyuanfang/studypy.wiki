# 安装fastapi
先pip安装fastapi和uvicorn

```
pip install fastapi
pip install uvicorn
```

# 第一个路由
新建main.py，开始第一个路由

```
from fastapi import FastAPI
app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello World"}
```

在项目路径运行命令：`uvicorn main:app --reload --port=80`

打开浏览器，输入 http://localhost ，展示{"message":"Hello World"}

# 获取路由参数
```
@app.get("/books/{book_id}")
async def get_book(book_id):
    return {"book_id": book_id}
```
这里用{book_id}代表路径参数，可以用book_id获取到值

打开浏览器，输入 http://localhost/books/2  ,展示{"book_id":"2"}

# 查看api文档
fastapi之所以用的多，一是简单，二是性能好，三是直接集成openapi接口规范。

它自动根据代码生成接口文档，这样减少开发工作量，也避免接口和文档不一致。

通过 http://localhost/docs 可以直接访问接口文档

而且每个接口还提供了Try it out 按钮，可以直接调用接口看输入和输出。

# 绑定静态页面
为了方便的体验vue3，我们用fastapi访问静态html的方式

在studypy项目中新建一个文件夹，命名static，里面创建一个html文件，叫index.html

先pip安装 aiofiles `pip install aiofiles `

然后在main.py中添加

```
from fastapi.staticfiles import StaticFiles

app = FastAPI()
app.mount("/static", StaticFiles(directory="static"), name="static")
```
浏览器打开 http://localhost/static/index.html 就可以看到一个空页面，这是因为body里没有内容

解释一下app.mount方法：

第一个参数是访问路径，第二个是静态文件夹地址，name无所谓。我们如果把第一个static改成vue，那么刷新页面就会报not found。

但使用http://localhost/vue/index.html 可以访问到，相当于路径中的vue还是指向static文件夹。我们还是改回static。

接下来就可以编辑index.html页面来体验vue了。具体看[vue3](https://github.com/iyuanfang/studypy/wiki/vue3)

