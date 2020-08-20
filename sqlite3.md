python3自带了sqlite3的包，无需安装

学习源码见：[use_sqlite.py](https://github.com/iyuanfang/studypy/blob/master/use_sqlite.py)

# 1.连接sqlite库

先使用sqlite3创建数据库，创建use_sqlite.py

```
import sqlite3

conn = sqlite3.connect('study.db')

print("sqlite opened")
```

会自动在代码同目录创建study.db文件，这就是sqlite的库文件，无需安装软件比如mysql，是不是很方便啊！

可以使用 [sqlitebrowser](https://sqlitebrowser.org/) 查看数据库

# 2.创建Book表：
```
c = conn.cursor()

c.execute('''CREATE TABLE Book
       (ID INTEGER PRIMARY KEY AUTOINCREMENT  NOT NULL,
       Title           TEXT    NOT NULL,
       WordNum          INT     NOT NULL);''')

conn.commit()
print("Table Book created successfully")
conn.close()
```
# 3.插入一行记录：
这里直接使用sql语句来插入
```
c.execute("INSERT INTO Book (ID,Title,WordNum) values (null,'study py',100000)")
conn.commit()
```
增删改都需要commit，最后conn.close()。

ID设置为自增的，所以指定为null，会自动赋值。也可以指定值，但一般不建议。

# 4.查询插入的记录：
```
rows = c.execute("SELECT * from Book")
for row in rows:
    print("Book id=" + str(row[0]) + ",title=" + row[1] + ",wordNum=" + str(row[2]))
```

# 5.更新一条记录：
```
c.execute("UPDATE Book set WordNum=200000 where ID=2")
conn.commit()
```
再查询刚更新的记录,这里用fetchone只读一条数据
```
row = c.execute("SELECT * from Book where ID=2").fetchone()
print("--Book id=" + str(row[0]) + ",title=" + row[1] + ",wordNum=" + str(row[2]))
```
# 6.删除一条记录：
```
row=c.execute("DELETE from Book where ID=1")
print("delete rows:"+str(row.rowcount))
conn.commit()
```

最后不要忘了关闭连接
`conn.close() `