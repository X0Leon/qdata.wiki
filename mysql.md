## MySQL

### 关系型数据库

基于数学上完备的关系模型而诞生的关系数据库，基于表（Table）的一对多的关系是其基础。表示数据库中存放关系数据的集合，一个数据库里通常包含多个表，表和表之间通过外键关联。要操作数据库，首先需要连接到数据库，一个数据库的连接称为Connection，连接到数据库后需要打开游标Cursor，通过游标执行SQL语句，并获得执行结果。

### 客户端/驱动

Python定义了一套操作数据库的API接口，任何数据库要连接到Python，只需提供符合Python标准的数据库驱动即可，例如SQLite的驱动内置在Python标准库中（import sqlite3），MySQL驱动需要安装，可以选择用MySQL官方提供的[mysql-connector-python](https://github.com/mysql/mysql-connector-python)驱动，或者纯python实现的客户端[PyMySQL](https://github.com/PyMySQL/PyMySQL)等，这里我们以PyMySQL为例。
