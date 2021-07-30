依赖管理：<parent></parent>    <dependencyManagement></dependencyManagement>

配置单数据源：引入JDBC依赖  spring-boot-starter-jdbc
  直接配置所需要的bean  数据源相关DataSource（根据选择的连接池实现决定）；事务相关PlatformTransactionManager（DataSourceTransactionManager）； 
  transactionTemplate  操作相关（JdbcTemplate）
  Spring Boot做了哪些配置？ DataSourceAutoConfiguration（配置DataSource）  
                         DataSourceTransactionManagerAutoConfiguration（配置DataSourceTransactionManager）
                         JdbcTemplateAutoConfiguration（配置JdbcTemplate）

？配置多数据源：不同数据源的配置要分开；关注每次使用的数据源（有多个DataSource时系统如何判断；对应的设施（事务、ORM等）如何选择DataSource）
    手工配置两组DataSource及相关内容
    与Spring Boot协同工作  配置@Primary类型的Bean；排除Spring Boot的自动配置（DataSourceAutoConfiguration； 
    DataSourceTransactionManagerAutoConfiguration；JdbcTemplateAutoConfiguration）

好用的连接池：HikariCP  快-->字节码级别优化（很多方法通过JavaAssist生成）；大量小改进（用FastStatementList代替ArrayList；无锁集合ConcurrentBag；代理类的优化， 
    比如用invokestatic代替了invokevirtual）
    常用HikariCP配置参数：spring.datasource.hikari.maximumPoolSize=10
                        spring.datasource.hikari.minimumIdle=10
                        spring.datasource.hikari.idleTimeout=600000
                        spring.datasource.hikari.connectionTimeout=30000
                        spring.datasource.hikari.maxLifetime=1800000
    Alibaba Druid: 详细的监控；ExceptionSorter，针对主流数据库的返回码都有支持；SQL防注入；内置加密配置；众多扩展点，方便进行定制
    数据源配置： Filter配置 spring.datasource.druid.filters=stat,config,wall,log4j
               密码加密 spring.datasource.password=<加密密码>； 
               spring.datasource.druid.filter.config.enabled=true;spring.datasource.druid.filter.config.enabled=true;
               spring.datasource.druid.connection-properties=config.decrypt=true;config.decrypt.key=<public-key>
    SQL防注入：spring.datasource.druid.filter.wall.enabled=true;spring.datasource.druid.filter.wall.db-type=h2;
              spring.datasource.druid.filter.wall.config.delete-allow=false;spring.datasource.druid.filter.wall.config.drop-table-allow=false


通过Spring JDBC访问数据库
    spring-jdbc：core，JdbcTemplate等相关核心接口和类；datasource，数据源相关的辅助类；object，将基本的JDBC操作封装成对象；support，错误码等其他辅助工具
    常用的Bean注解：@Component；@Repository；@Service；@Controller；@RestController
    建议：数据库的操作放在Repository定义的Bean中；业务的服务使用Service注解；Spring MVC使用Controller注解
    简单的JDBC操作：JdbcTemplate（query，queryForObject，queryForList，update，execute）

Spring的事务抽象
    一致的事务模型
    事务抽象的核心接口：PlatformTransactionManager（DataSourceTransactionManager，HibernateTransactionManager，JtaTransactionManager）
                     TransactionDefinition（Propagation，Isolation，Timeout，Read-only status）
    void commit(TransactionStatus status) throws TransactionException;
    void rollback(TransactionStatus status) throws TransactionException;
    TransactionStatus getTransaction(@Nullable TransactionDefinition definition) throws TransactionException;
    事务传播特性
    传播性                           值                          描述
    PROPAGATION_REQUIRED             0                    当前有事务就用当前的，没有就用新的
    PROPAGATION_SUPPORTS             1                    事务可有可无，不是必须的
    PROPAGATION_MANDATORY            2                    当前一定要有事务，不然就抛异常
    PROPAGATION_REQUIRES_NEW         3                    无论是否有事务，都起个新的事务
    PROPAGATION_NOT_SUPPORTED        4                    不支持事务，按非事务方式运行
    PROPAGATION_NEVER                5                    不支持事务，如果有事务则抛异常
    PROPAGATION_NESTED               6                    如果有事务就在当前事务里再起一个事务，里面的事务有自己的属性，里面的事务回滚不会影响外面的事务

    事务隔离特性
    
    编程式事务：TransactionTemplate（TransactionCallback，TransactionCallbackWithoutResult）；PlatformTransactionManager（可以传入 
    TransactionDefinition进行定义）
    声明式事务：
        基于注解的配置方式：开启事务注解的方式@EnableTransactionManagement  或  <tx:annotation-driven/>
                         
                         @Transactional（transactionManager，propagation，isolation，timeout，readOnly，怎么判断回滚）
                         为类做了一个代理，需要调用代理类才可以去执行被代理类增强的方法；如果方法是在类的内部去做调用，意味着没有走代理方法

Spring的JDBC异常抽象
    Spring会将数据操作的异常转换为DataAccessException，无论使用何种数据访问方式，都能使用一样的异常
    Spring是怎么认识那些错误码的？通过SQLErrorCodeSQLExceptionTranslator解析错误码
    ErrorCode定义（org/springframework/jdbc/support/sql-error-codes.xml; Classpath下的sql-error-codes.xml）

Spring Data JPA
    Hibernate:一款开源的对象关系映射（Object/Relational Mapping）框架，屏蔽了底层数据库的各种细节
    JPA：Java Persistence API，JPA为对象关系映射提供了一种基于POJO的持久化模型，简化数据持久化代码的开发工作，为Java社区屏蔽不同持久化API的差异
    
    定义JPA的实体对象：使用注解
    实体：@Entity、@MappedSuperclass；@Table(name)
    主键：@Id  @GeneratedValue(strategy, generator); @SequenceGenerator(name, sequenceName)
    映射：@Column(name, nullable, length, insertable, updatable); @JoinTable(name), @JoinColumn(name)
    关系：@OneToOne, @OneToMany, @ManyToOne, @ManyToMany; @OrderBy

    Project Lombok功能
    @Getter/@Setter
    @ToString
    @NoArgsConstructor/@RequiredArgsConstructor/@AllArgsConstructor
    @Data  
    @Builder  
    @Slf4j/@CommonsLog/@Log4j2

    Repository
    @EnableJpaRepositories
    Repository

    MyBatis:一款优秀的持久层框架；支持定制化SQL、存储过程和高级映射
    
NoSQL
    通过Docker辅助开发
        Docker常用命令  镜像相关docker pull <image>  docker search <image>
                容器相关  docker run--把一个镜像运行起来变成一个容器; 
                         docker start/stop <容器名> 启动和停止容器的命令; docker ps <容器名>;
                         docker run -d,后台运行容器；-e，设置环境变量；--expose/-p 宿主端口：容器端口；--name，指定容器名称；--link，链接不同容器；-v 宿主目 录：容器目录
                
    在Spring中访问MongoDB

    在Spring中访问Redis
        Spring对Redis的支持：Spring Data Redis  ==>  支持的客户端Jedis/Lettuce；RedisTemplate；Repository支持
        Jedis客户端的简单使用
        Jedis不是线程安全的；通过JedisPool获得Jedis实例；直接使用Jedis中的方法
        @Bean
        @ConfigurationProperties("redis")
        public JedisPoolConfig jedisPoolConfig(){
               return new JedisPoolConfig();
        }
        @Bean(destroyMethod = "close")
        public JedisPool jedisPool(@Value("${redis.host}") String host) {
               return new JedisPool(jedisPoolConfig(), host);
        }
    Redis的哨兵与集群模式
        Redis Sentinel是Redis的一种高可用方案  监控、通知、自动故障转移、服务发现
    了解Spring的缓存抽象
    
数据访问
    Project Reactor
        在计算机中，响应式编程或反应式编程（Reactive Programming）是一种面向数据流和变化传播的编程范式。这意味着可以在编程语言中很方便地表达静态或动态的数据流，而相关的计算模型会自动将变化的值通过数据流进行传播
        Reactive Stream
        一些核心的概念：
        Operators-Publisher/Subscriber-->（Nothing Happens Until You subscribe(); Flux[0..N]-onNext()、onComplete()、onError(); Mono[0..1] - onNext()、onComplete()、onError()）
        Backpressure-->Subscription; onRequest()、onCancel()、onDispose()
        线程调度Schedulers-->immediate()/single()/newSingle();elastic()/parallel()/newParallel()
        错误处理-->onError/onErrorReturn/onErrorResume; doOnError/doFinally
    通过Reactive的方式访问Redis
    通过Reactive的方式访问MongoDB
    通过Reactive的方式访问RDBMS
    通过AOP打印数据访问层的摘要

Spring MVC
    Spring MVC Controller
        认识Spring MVC 
            DispatcherServlet  所有请求的入口
                Controller:定义了每个请求的处理逻辑
                xxxResolver
                    ViewResolver
                    HandlerExceptionResolver
                    MultipartResolver
                HandlerMapping：请求映射到controller上面
    
    Spring MVC中的常用注解
        @Controller
          @RestController：结合了controller和responseBody
        @RequestMapping：定义了controller处理哪些请求
          @GetMapping / @PostMapping
          @PutMapping / @DeleteMapping
        @RequestBody / @ResponseBody / @ResponseStatus
    
    Spring应用上下文
        ApplicationContext
            如果是需要对底层的bean做增强，需要将切面放到底层，在底层开启上下文增强
            如果需要对底层和上层的bean都做增强，需要将切面放到底层，同时在底层和上层都开启上下文增强

    请求的处理机制
        DispatcherServlet
            绑定一些Attribute：WebApplicationContext / LocaleResolver / ThemeResolver
            处理Multipart：如果是，则将请求转为MultipartHttpServletRequest
            Handler处理：如果找到对应Handler，执行Controller及前后置处理器逻辑
            处理返回的Model，呈现视图
    定义处理方法
    Spring MVC中的视图解析机制
    Spring MVC中的常用视图
    静态资源与缓存
    Spring MVC中的异常处理机制
    Spring MVC的切入点

访问Web资源
    通过RestTemplate访问Web资源
    RestTemplate的高阶用法
    简单定制RestTemplate
    通过WebClient访问Web资源
    
Web开发进阶
    RESTful Web Service
    HATEOAS
    Spring Data REST
    分布式环境中解决Session的问题
    使用WebFlux代替Spring MVC
    
Spring Boot
    Spring Boot的组成部分
    自动配置的实现原理
    起步依赖及其实现原理
    Spring Boot的配置加载机制
    理解配置背后的PropertySource抽象
    
