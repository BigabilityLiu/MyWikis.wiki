[ScalaTestingWithSpecs2](https://www.playframework.com/documentation/2.6.x/ScalaTestingWithSpecs2)
# 配置测试数据库
## 方法一 使用test configuration
在test目录下新建文件，文件目录为test/resources/application.conf
配置数据库信息，例如
`
slick.dbs.default.driver="slick.driver.MySQLDriver$"
slick.dbs.default.db.driver="com.mysql.jdbc.Driver"
slick.dbs.default.db.url="jdbc:mysql://127.0.0.1/testDB"
slick.dbs.default.db.user="root"
slick.dbs.default.db.password=""
`