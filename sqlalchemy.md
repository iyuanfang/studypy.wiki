sqlalchemy是python最受欢迎的orm框架，我们以实战为主

# 1.创建Book model
我们创建一个Book类来与sqlite中的Book表映射
为了代码更清晰，我们创建了一个model包，在这里创建一个[book.py](https://github.com/iyuanfang/studypy/blob/master/model/book.py)

```
from sqlalchemy import Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()


class Book(Base):
    __tablename__ = 'Book'
    id = Column(Integer, primary_key=True)
    title = Column(String(20))
    wordNum = Column(Integer)
```
