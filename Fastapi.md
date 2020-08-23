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

# 跑通官方案例
学习代码的最好方法是实战，而不是把文档从头看到尾

而实战最好步骤又是三步：

**1. 先跑起来成功的案例**

**2. 通过修改出错，搞懂每个文件，每行语句的含义**

**3. 自己尝试从头做，不要完全照抄案例**

为什么不是直接从第三步开始呢？因为如果没有搞懂原理，自己从头做很费时间，出错也不知道为什么。

而第一步可以知道成功跑起来是什么样的，同时增强信心。

第二步则全面搞懂案例和原理，通过故意出错（比如删除一个方法，修改一个定义）来明白错误对应什么，然后自己做才会更快。

我们来跑通fastapi官方与sqlalchemy集成的一个案例。

fastapi官方案例文档在这里[fastapi官方sqlachemy文档](https://fastapi.tiangolo.com/tutorial/sql-databases/)

## 第一步
我完全照搬文档代码，先创建sql_app包，然后创建各个类，具体可以参见[sql_app](https://github.com/iyuanfang/studypy/tree/master/sql_app)

然后在项目目录命令行运行：uvicorn sql_app.main:app --reload --port=80 就可以跑起来，我喜欢直接绑在80端口

在浏览器输入[接口文档](http://localhost/docs) 可以看到fastapi自动生成的接口文档，这里遵循openapi规范

你也可以在里面通过每个方法的try it out 按钮来尝试调用，先创建一个user，然后创建一个对应的item，然后查询

## 第二步
我们来理解下案例的代码结构。

[database.py](https://github.com/iyuanfang/studypy/blob/master/sql_app/database.py) 来初始化数据库

有两个类，一个User，一个Item，1对n的关联，一个item对于一个user，一个user有多个item

[models.py](https://github.com/iyuanfang/studypy/blob/master/sql_app/models.py) 是数据模型的定义，继承了Base 类

[schemas.py](https://github.com/iyuanfang/studypy/blob/master/sql_app/schemas.py) 是接口层模型的定义，继承Pydantic的BaseModel

然后[crud.py](https://github.com/iyuanfang/studypy/blob/master/sql_app/crud.py) 做数据层的操作，也就是CRUD，使用sqlalchemy

[main.py](https://github.com/iyuanfang/studypy/blob/master/sql_app/main.py) 就是fastapi的路由层代码，它接收api参数，进行路由，并调用crud.py 完成数据处理

我做java较多，比较习惯分层和分类，不太习惯一个文件里多个类，所以看明白了案例后，准备自己按分层的逻辑实现一遍

所以第三步就是我自己的重写，[rewrite](https://github.com/iyuanfang/studypy/wiki/rewrite)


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

