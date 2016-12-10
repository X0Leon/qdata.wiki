## SQLAlchemy

[SQLAlchemy](http://www.sqlalchemy.org/)是python社区知名的对象关系映射（ORM）库，即将面向对象的python程序与关系模型的数据库建立映射，这样可以免去直接用SQL语句来操作数据库。这里使用sqlalchemy+pymysql来建立连接引擎：
```python
from sqlalchemy import create_engine,Table,Column,Integer,String,MetaData,ForeignKey
db_engine=create_engine("mysql+pymysql://username:password@localhost:3306/test_db", echo=True)
```
语法：`create_engine("数据库类型+数据库驱动://数据库用户名:数据库密码@IP地址:端口/数据库"，其他参数)`
上文当中echo=True是开启调试，这样当我们执行文件的时候会提示相应的文字。

元数据

元数据就是描述数据的数据，`metadata=MetaData(engine)`，创建时绑定要连接引擎，当我们对这个metadata实例进行操作的时候就会直接连接到数据库。

添加表结构
```python
user=Table('user',metadata,
           Column('id',Integer,primary_key=True),
           Column('name',String(20)),
           Column('fullname',String(40)),
           )
address_table = Table('address', metadata,
                      Column('id', Integer, primary_key=True),
                      Column('user_id', None, ForeignKey('user.id')),
                      Column('email', String(128), nullable=False)
                      )
```
执行创建

`metadata.create_all()`，因为已将将表结构存到了metadata里面，然后让metadata执行create_all()方法，这样就向数据库里创建了user和address表。