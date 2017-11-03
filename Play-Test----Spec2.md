[ScalaTestingWithSpecs2](https://www.playframework.com/documentation/2.6.x/ScalaTestingWithSpecs2)
# 配置测试数据库
## 方法一 使用test configuration
在test目录下新建文件，文件目录为test/resources/application.conf
<br>
配置数据库信息，例如
```
slick.dbs.default.driver="slick.driver.MySQLDriver$"
slick.dbs.default.db.driver="com.mysql.jdbc.Driver"
slick.dbs.default.db.url="jdbc:mysql://127.0.0.1/testDB"
slick.dbs.default.db.user="root"
slick.dbs.default.db.password=""
```
然后在测试文件中使用
```
val app = new GuiceApplicationBuilder()
    .overrides(bind[UserDS].to[UserDSMySQL])
    .in(Mode.Test)
    .build()
val userDS = app.injector.instanceOf[UserDS]
```
## 方法二 在测试用例文件类配置数据库
```
val app = new GuiceApplicationBuilder()
      .configure(Map(
        "slick.dbs.default.driver" -> "slick.driver.MySQLDriver$",
        "slick.dbs.default.db.driver" -> "com.mysql.jdbc.Driver",
        "slick.dbs.default.db.url" -> "jdbc:mysql://127.0.0.1/testDB",
        "slick.dbs.default.db.user" -> "root",
        "slick.dbs.default.db.password" -> ""))
    .in(Mode.Test)
    .build()
  val userDS = app.injector.instanceOf[UserDS]
```
