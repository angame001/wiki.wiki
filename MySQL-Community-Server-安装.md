Mysql Community Server官网**下载链接** [https://dev.mysql.com/downloads/mysql/](下载链接)

***

* **管理员权限打开**cmd，cd到你MySQL的bin文件夹下，输入以下命令进行初始化数据库存储文件：`mysqld.exe --initialize --console`
* 这条命令会初始化数据库的基本存储结构和一些数据表格，默认用户名为root。**一定记得加上--console**，你才能在接下来打印的日志里看到密码。别想着不加--console找日志看密码，默认情况下不会生成日志文件滴。格式如下：
`root@localhost:Uyejdm3,c8`
Uyejdm3,c8就是你的密码，记下来，后面会用到。
这样mysql的路径下就会生成data文件夹，里面包含mysql初始化生成的数据文件，你以后的数据库和数据也都会存放在这个路径下。

***

* 继续执行如下命令创建Mysql的Windows服务：
`mysqld.exe -install`

* 如果你想删除服务了，执行如下命令：
`mysqld.exe -remove mysql`

***
* 启动服务执行windows的命令行：
`net start mysql`

* 停止服务则是：
`net stop mysql`

***

* **修改密码**
这个步骤很关键，初始化时产生的密码只是临时密码，存在有效期，如果过了有效期没改密码，则只能重新安装 **注意：需要服务器启动成功后才能登录mysql哈**

* 还是在cmd里，执行以下命令登录mysql：
`mysql -u root -p`
键入命令后需要你输入密码回车登录。

* 接着修改user表中root这个用户的密码，输入以下SQL语句。
`ALTER USER 'root'@'localhost' IDENTIFIED BY '这里的汉字换成你的新密码';`
* 注意：root@localhost用户名和域名一定要加单引号哈，不然mysql提示你没得这个用户。
