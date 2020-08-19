python3自带了sqlite3的包，无需安装

先使用sqlite3创建数据库，创建use_sqlite.py

```
import sqlite3

conn = sqlite3.connect('study.db')

print("sqlite opened")
```

会自动在代码同目录创建study.db文件，这就是sqlite的库文件，无需安装软件比如mysql，是不是很方便啊！

可以使用 [sqlitebrowser](https://sqlitebrowser.org/) 查看数据库

用下面的语句创建Book表：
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
再用插入一行记录：
```
c.execute("INSERT INTO Book (ID,Title,WordNum) values (null,'study py',100000)")
conn.commit()
```
放在conn.close()之前。
ID设置为自增的，所以指定为null，会自动赋值。也可以指定值，但一般不建议。

