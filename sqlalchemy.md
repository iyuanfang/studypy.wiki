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
    id = Column(Integer, primary_key=True, autoincrement=True)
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
```
## 增加一条Book记录
这里先初始化book对象
add后记得要调用commit
```
book = Book(title="study py", wordNum=30000)
session.add(book)
session.commit()
```

## 查询Book表全部记录
大家可以看到，通过sqlalchemy不用写sql语句了，而且query出来直接就映射成了Book对象

sqlite的表名和字段名都是不区分大小写的，我们Book类属性为id，而数据库中为ID，仍然可以正确映射
```
books = session.query(Book).all()
for book in books:
    print("Book id=" + str(book.id) + ",title=" + book.title + ",wordNum=" + str(book.wordNum))
```
## 查询Book表并只取第一条记录
```
book = session.query(Book).first()
print("--Book id=" + str(book.id) + ",title=" + book.title + ",wordNum=" + str(book.wordNum))
```

## 查询Book表加一个查询条件,id=2
使用filter函数，注意这里是==2
```
book = session.query(Book).filter(Book.id == 2).first()
print("----Book id=" + str(book.id) + ",title=" + book.title + ",wordNum=" + str(book.wordNum))
```

## 修改
```
session.query(Book).filter(Book.id == 2).update({"title": "updated"})
session.commit()
```

## 删除
```
session.query(Book).filter(Book.id > 5).delete()
session.commit()
```