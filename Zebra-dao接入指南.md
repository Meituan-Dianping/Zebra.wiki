# 1 zebra-dao介绍
zebra-dao是对mybatis-spring的轻量级封装，mybatis-spring主要用于mybatis和spring进行整合。相关基础知识可参考：

mybatis中文官方文档：http://www.mybatis.org/mybatis-3/zh/index.html

mybatis-spring中文官方文档：http://www.mybatis.org/spring/zh/

在应用访问数据库的架构中，zebra-dao所处的位置如下所示：

![]()

zebra-dao具备原生mybatis或者mybatis-spring的所有功能，其用法本质上就是mybatis的用法。
此外，zebra-dao额外提供了：分页插件、异步化接口、多数据源等功能。

# 2 为什么必须接入zebra-dao
假如使用了zebra-dao，cat中的SQL显示的是类名＋方法名；假如没有使用zebra-dao，cat中的SQL显示的是具体的sql语句。例如：
**group-service**使用zebra-dao：**

![]()

**而在medis-web没有使用zebra-dao：**

![]()

**前者优于后者，因为前者能保证唯一且方便定位，而后者不方便定位代码，且当有相同sql语句时，无法判断是何处的代码。**

# 3 接入指南
## 3.1 pom依赖
```
<dependencies>
  <!--zebra-dao依赖，其内部依赖了mybatis、mybatis-spring-->
   <dependency>
   <groupId>com.dianping.zebra</groupId>
   <artifactId>zebra-dao</artifactId>
  </dependency>
  <!--Zebra数据源相关依赖-->
  <dependency>
   <groupId>com.dianping.zebra</groupId>
   <artifactId>zebra-api</artifactId>
  </dependency>
  <!--zebra监控-->
  <dependency>
   <groupId>com.dianping.zebra</groupId>
   <artifactId>zebra-ds-monitor-client</artifactId>
  </dependency>
  <!--Spring 相关依赖，请使用3.0以上版本-->
  <dependency>
   <groupId>org.springframework</groupId>
   <artifactId>spring-context</artifactId>
   <version>${spring.version}</version>
  </dependency>
  <dependency>
   <groupId>org.springframework</groupId>
   <artifactId>spring-jdbc</artifactId>
   <version>${spring.version}</version>
  </dependency>
</dependencies>
```
## 3.2 spring整合
zebra-dao与spring整合主要分为3个步骤：

1、配置数据源，请参考：![zebra读写分离接入指南]()如何配置一个GroupDataSource，或者分库分表接入指南如何配置一个ShardDataSource

2、配置SqlSessionFactoryBean

3、配置ZebraMapperScannerConfigurer。

**注意：对于第3步要特别注意, 需要使用zebra-dao提供的ZebraMapperScannerConfigurer来替代mybatis-spring原生的MapperScannerConfigurer。**

### 3.2.1 方式一：xml方式整合
```
<!--第1步：配置数据源，省略-->

<!--第2步：配置SqlSessionFactoryBean-->
<bean id="zebraSqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
	<!--dataource-->
	<property name="dataSource" ref="datasource"/> 
	<!--Mapper files-->
	<property name="mapperLocations" value="classpath*:config/sqlmap/**/*.xml" />
	<!--这里改成实际entity目录,如果有多个，可以用,;\t\n进行分割-->
	<property name="typeAliasesPackage" value="com.xmd.xxx.entity" /> 
</bean>

<!--第3步：配置ZebraMapperScannerConfigurer-->
<bean class="com.dianping.zebra.dao.mybatis.ZebraMapperScannerConfigurer">
	<!--这里改成实际dao目录,如果有多个，可以用,;\t\n进行分割-->
    <property name="basePackage" value="com.xmd.xxx.dao" />
    <property name="sqlSessionFactoryBeanName" value="zebraSqlSessionFactory"/>
</bean> 
```

### 3.2.2 方式二：注解方式整合
```
@Configuration
public class ZebraConfiguration {
  //第1步：配置数据源，省略 
  
  //第2步：配置SqlSessionFactoryBean
	@Bean(name="zebraSqlSessionFactory")
	public SqlSessionFactoryBean sqlSessionFactory(DataSource dataSource) throws IOException {
		SqlSessionFactoryBean ssfb = new SqlSessionFactoryBean();
		ssfb.setDataSource(dataSource);
		PathMatchingResourcePatternResolver resolver = new PathMatchingResourcePatternResolver();
		ssfb.setMapperLocations(resolver.getResources("classpath*:config/sqlmap/**/*.xml"));
    ssfb.setTypeAliasesPackage("com.xmd.xxx.entity");
		return ssfb;
	}

  //第3步：配置ZebraMapperScannerConfigurer
	@Bean
	public ZebraMapperScannerConfigurer mapperScannerConfigurer() throws IOException {
		ZebraMapperScannerConfigurer configurer = new ZebraMapperScannerConfigurer();
		configurer.setSqlSessionFactoryBeanName("zebraSqlSessionFactory");
		configurer.setBasePackage("com.xmd.xxx.dao");
		return configurer;
	}
}
```
# 4 附加功能
zebra-dao的附加功能主要是为了方便使用提供的一些功能。用户可以根据自己的实际情况，选择是否接入。
## 4.1 多数据源
### 4.1.1 背景
对于一些复杂的业务，一个应用中可能需要访问多个库，对应的就需要有多个数据源，每个数据源访问不同的库。原始的mybatis多数据源配置比较复杂，针对每个数据源(DataSource)配置，都需要配置对应的SqlSessionFactory和MapperScannerConfigurer。
zebra-dao 

### 4.1.2 配置ZebraRoutingDataSource
```
<!--1、定义两个GroupDataSource数据源-->
<bean id="zebraDataSource" class="com.dianping.zebra.group.jdbc.GroupDataSource"
		init-method="init">
		<property name="jdbcRef" value="zebra" />
   <!--其他属性...-->
	</bean>
<bean id="zebra_utDataSource" class="com.dianping.zebra.group.jdbc.GroupDataSource"
		  init-method="init">
		<property name="jdbcRef" value="zebra_ut" />
  <!--其他属性...-->
</bean>

<!--2、配置RoutingDataSource-->
<bean id="routingDatasource" class="com.dianping.zebra.dao.datasource.ZebraRoutingDataSource">
		<property name="targetDataSources">
      <!--其中key属性将在后面的@ZebraRouting注解中使用到-->
			<map>
				<entry key="zebra" value-ref="zebraDataSource"/>
				<entry key="zebra_ut" value-ref="zebra_utDataSource"/>
			</map>
		</property>
    <!--在为指定的情况下，默认走的数据源-->
		<property name="defaultTargetDataSource" value="zebra_ut"/>
	</bean>

 <!--3、配置SqlSessionFactoryBean，注意dataSource属性引用的是RoutingDataSource-->
	<bean id="zebraSqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
		<property name="dataSource" ref="routingDatasource" />
		<property name="mapperLocations" value="classpath*:config/sqlmap/**/*.xml" />
		<property name="typeAliasesPackage" value="com.dianping.zebra.dao.entity" />
	</bean>
<!--4、配置ZebraMapperScannerConfigurer-->
<bean class="com.dianping.zebra.dao.mybatis.ZebraMapperScannerConfigurer">
		<property name="sqlSessionFactoryBeanName" value="zebraSqlSessionFactory"/>
		<property name="basePackage" value="com.dianping.zebra.dao.mapper"/>
</bean>
```
