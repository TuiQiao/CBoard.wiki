---
*配置 -> 数据源管理 -> 选择数据类型JDBC*
![jdbc](https://raw.githubusercontent.com/yzhang921/CloudResource/gif/gif/cboard/jdbc_datasource.jpg)

**注意：**
添加之前确认*WEB-INF\lib*下面已经包含了对应的JDBC驱动包
可通过
* Maven方式在打包之前修改pom.xml(推荐)
* 应用在Web容器解包之后拷贝驱动到WEB-INF\lib
```json
{
  "datasource name": SQLServer156,
  "driver": "com.microsoft.sqlserver.jdbc.SQLServerDriver",
  "jdbcurl": "jdbc:sqlserver://host:1433;databaseName=olap_paydb",
  "password": "****",
  "username": "username"
}
```