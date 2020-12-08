依赖管理：<parent></parent>    <dependencyManagement></dependencyManagement>

配置单数据源：引入JDBC依赖  spring-boot-starter-jdbc
  直接配置所需要的bean  数据源相关DataSource（根据选择的连接池实现决定）；事务相关PlatformTransactionManager（DataSourceTransactionManager）； 
  transactionTemplate  操作相关（JdbcTemplate）
  Spring Boot做了哪些配置？ DataSourceAutoConfiguration（配置DataSource）  
                         DataSourceTransactionManagerAutoConfiguration（配置DataSourceTransactionManager）
                         JdbcTemplateAutoConfiguration（配置JdbcTemplate）

配置多数据源：不同数据源的配置要分开；关注每次使用的数据源（有多个DataSource时系统如何判断；），