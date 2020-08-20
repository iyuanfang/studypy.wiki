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
# 2.创建[use_sqlalchemy.py](https://github.com/iyuanfang/studypy/blob/master/use_sqlalchemy.py)
1. 生成engine，连接sqlite库文件，我们这里是study.db
2. 生成session
3. session.query并循环打印
```
from model.book import Book
from sqlalchemy import create_engine
from sqlalchemy.orm import Session


engine = create_engine("sqlite:///study.db")

session = Session(engine)
print("sqlalchemy create session")

books = session.query(Book).all()
for book in books:
    print("Book id=" + str(book.id) + ",title=" + book.title + ",wordNum=" + str(book.wordNum))

session.close()
```
