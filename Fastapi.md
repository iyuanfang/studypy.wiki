pip install fastapi
pip install uvicorn

先pip安装fastapi和uvicorn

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

```
@app.get("/books/{book_id}")
async def get_book(book_id):
    return {"book_id": book_id}
```
这里用{book_id}代表路径参数，可以用book_id获取到值

打开浏览器，输入 http://localhost/books/2  ,展示{"book_id":"2"}
