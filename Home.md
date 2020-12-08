依赖管理：<parent></parent>    <dependencyManagement></dependencyManagement>

配置单数据源：引入JDBC依赖  spring-boot-starter-jdbc
  直接配置所需要的bean  数据源相关DataSource（根据选择的连接池实现决定）；事务相关PlatformTransactionManager（DataSourceTransactionManager）； 
  transactionTemplate  操作相关（JdbcTemplate）
