pip install fastapi
pip install uvicorn

先pip安装fastapi和uvicorn

新建main.py，开始第一个路由

`from fastapi import FastAPI`

`app = FastAPI()`


`@app.get("/")`
`async def root():`
    `return {"message": "Hello World"}`

在项目路径运行命令：uvicorn main:app --reload --port=80

打开浏览器，输入 localhost，展示{"message":"Hello World"}