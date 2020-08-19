python3自带了sqlite3的包，无需安装

先使用sqlite3创建数据库，创建use_sqlite.py

```
import sqlite3

conn = sqlite3.connect('study.db')

print("sqlite opened")
```

会自动在代码同目录创建study.db文件，这就是sqlite的库文件，无需安装软件比如mysql，是不是很方便啊！