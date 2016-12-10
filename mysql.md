## MySQL

### 关系型数据库

基于数学上完备的关系模型而诞生的关系数据库，基于表（Table）的一对多的关系是其基础。表示数据库中存放关系数据的集合，一个数据库里通常包含多个表，表和表之间通过外键关联。要操作数据库，首先需要连接到数据库，一个数据库的连接称为Connection，连接到数据库后需要打开游标Cursor，通过游标执行SQL语句，并获得执行结果。

### 安装

* Windows：用installer至少安装Server（开发用密码设置为password，自带测试数据库：world）和Workbench（GUI），client选用自带终端或者Python驱动，当然在Workbench里面可以直接做CRUD的SQL语句执行等工作。
* Linux：（待补充）

例：（查看、创建和使用数据库）
```sql
SHOW DATABASES; -- 查看数据库
CREATE DATABASE demo; -- 创建新的demo数据库
USE demo; -- 打开demo数据库
```
### SQL语句

资源：

* 概览：[Command cheatsheet](https://gist.github.com/hofmannsven/9164408) /
[SQL cheatsheet](http://cse.unl.edu/~sscott/ShowFiles/SQL/CheatSheet/SQLCheatSheet.html)
* 查询：[SQL learning](https://www.sqlteaching.com/) / 
[SQL join](https://lh4.googleusercontent.com/-RdjzcoAwBYg/UxTXWGJHgoI/AAAAAAAACrs/Gqbu6zyksgo/w852-h670/sql-joins.jpg) / [injection cheatsheet](http://pentestmonkey.net/cheat-sheet/sql-injection/mysql-sql-injection-cheat-sheet)

例：（创建用户、授权）
```sql
CREATE USER IF NOT EXISTS data IDENTIFIED BY 'password'; -- 用户data可在任意地方用密码'password'登陆
CREATE USER IF NOT EXISTS data@localhost IDENTIFIED BY 'password'; -- 限制在localhost登陆
flush privileges; -- 刷新MySQL的系统权限相关表
GRANT ALL privileges ON stock.* TO data@'%';  -- GRANT privileges ON dbname.tablename TO 'username'@'host'
GRANT ALL privileges ON stock.* TO data@'localhost';
flush privileges;

CREATE DATABASE IF NOT EXISTS stock;
```
Python库：

* 使用SQL语法来操作DataFrame的库：[pandasql](https://github.com/yhat/pandasql/)
* kennethreitz - SQL for Humans (package)：[records](https://github.com/kennethreitz/records)
* SQL和其他存储类型（如HDF5）之间转换：pandas或者[odo](https://github.com/blaze/odo)

### 客户端

Python定义了一套操作数据库的API接口，任何数据库要连接到Python，只需提供符合Python标准的数据库驱动即可，例如SQLite的驱动内置在Python标准库中（import sqlite3），MySQL驱动需要安装，可以选择用MySQL官方提供的[mysql-connector-python](https://github.com/mysql/mysql-connector-python)驱动，或者纯python实现的客户端[PyMySQL](https://github.com/PyMySQL/PyMySQL)等，这里我们以PyMySQL为例：
```python
import pymysql
conn = pymysql.connect(host='localhost', port=3306, user='root', password='password', db='world')
cur = conn.cursor()
cur.execute('SELECT * FROM city')
print(cur.description)
cur.execute('SELECT * FROM city LIMIT 2')
for row in cur:
    print(row)
cur.close()
conn.close()
```