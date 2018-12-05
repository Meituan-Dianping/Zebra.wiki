# 1 介绍
该文档主要介绍Zebra分库分表ShardDataSource的接入和使用，主要包括分库分表的背景知识、ShardDataSource的配置、分库分表规则的配置等。

# 2 准备
## 2.1 背景介绍
在一个业务刚上线时，可能使用某个单表存储数据。随着时间的推移和用户的增加，单表内的数据量会不断变大，总有一天数据量会大到一个难以处理的地步。这时仅仅一张表的数据就可能过亿甚至更多，无论是查询还是修改，对于它的操作都会很耗时，这时就需要考虑是否对数据库或表进行切分了。通过一系列的切分规则将数据水平分布到不同的库或表中，在通过相应的库路由或者表路由规则计算需要查询的具体的库表，以进行增删改操作（这里所说的拆分通常指水平切分)，可以参考[Zebra分库分表介绍](https://github.com/Meituan-Dianping/Zebra/wiki/Zebra%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%E4%BB%8B%E7%BB%8D)
# 3 数据源配置
## 3.1 添加依赖
依赖版本请参考[Zebra版本更新说明](https://github.com/Meituan-Dianping/Zebra/wiki/ReleaseNote)
```
<dependencies>
	<!-- 数据源 -->
	<dependency>
		<groupId>com.dianping.zebra</groupId>
		<artifactId>zebra-api</artifactId>
                <version>${version}</version>
	</dependency>
	<!-- CAT监控-->
	<dependency>
		<groupId>com.dianping.zebra</groupId>
		<artifactId>zebra-cat-client</artifactId>
                <version>${version}</version>
	</dependency>
<dependencies>
```
## 3.2 增加数据源配置
**添加Spring配置**

a.主要配置分库的DataSource。
下面的例子，定义好所有的分库后，最后使用ShardDataSource把以上所有定义的DataSource串起来。
```
<bean id="zebraDs0" class="com.dianping.zebra.group.jdbc.GroupDataSource" init-method="init" destroy-method="close">    
  <property name="jdbcRef" value="test" />    
  ......
</bean>
<bean id="zebraDs1" class="com.dianping.zebra.single.jdbc.SingleDataSource" init-method="init" destroy-method="close">  
    ......
</bean>
<bean id="zebraDs2" class="com.dianping.zebra.single.jdbc.SingleDataSource" init-method="init" destroy-method="close">  
  ......
</bean>
<!-- ShardDatasource接入配置 -->
<bean id="zebraDS" class="com.dianping.zebra.shard.jdbc.ShardDataSource" init-method="init">  
  <property name="dataSourcePool">    
    <map>      
      <entry key="id0" value-ref="zebraDs0"/>      
      <entry key="id1" value-ref="zebraDs1"/>      
      <entry key="id2" value-ref="zebraDs2"/>         
    </map>    
  </property>  
  <property name="routerFactory">    
    <bean class="com.dianping.zebra.shard.router.builder.XmlResourceRouterBuilder">        
      <constructor-arg value="spring/shard/router-local-rule.xml"/>    
    </bean>  
  </property>  
  <property name="parallelCorePoolSize" value="16" />  
  <property name="parallelMaxPoolSize" value="32" />  
  <property name="parallelWorkQueueSize" value="500" />  
  <property name="parallelExecuteTimeOut" value="3000" />
</bean>
```
b.分表规则配置(spring/shard/router-local-rule.xml)
```
<?xml version="1.0" encoding="UTF-8"?>
<router-rule>  
  <table-shard-rule table="tb">    
    <shard-dimension dbRule="#id#%4" dbIndexes="db[0-3]" tbRule="#id#.intdiv(4)%2" tbSuffix="alldb:[0,7]" isMaster="true">    
    </shard-dimension>  
  </table-shard-rule>
</router-rule>
```
## 3.3 增加监控配置
这个类似GroupDataSource的监控配置部分，参考[Zebra读写分离接入指南](https://github.com/Meituan-Dianping/Zebra/wiki/Zebra%E8%AF%BB%E5%86%99%E5%88%86%E7%A6%BB%E6%8E%A5%E5%85%A5)

# 4 规则配置
zebra的分库分表规则使用的是groovy脚本，理论上可以支持定制各种复杂的路由规则。在配置分表规则前，用户可以参考[如何选择合适的分表键、路由规则、分片数](https://github.com/Meituan-Dianping/Zebra/wiki/%E5%A6%82%E4%BD%95%E9%80%89%E6%8B%A9%E5%90%88%E9%80%82%E7%9A%84%E5%88%86%E8%A1%A8%E9%94%AE%EF%BC%8C%E8%B7%AF%E7%94%B1%E8%A7%84%E5%88%99%E5%8F%8A%E5%88%86%E7%89%87%E6%95%B0)，了解下分库分表不同类型规则的优缺点及适用范围、如何确定合适的分库分表数量等等。

## 4.1 配置详细说明
zebra分库分表规则目前支持平台配置或本地配置。但不管是那种配置，配置内容基本一致，我们先以下面一个配置大体说明下配置中每个属性的功能。

**本地配置XML：**
```
<?xml version="1.0" encoding="UTF-8"?>
<router-rule>  
  <table-shard-rule table="db_users" global="false" generatedPK="uid">    
    <shard-dimension dbRule="#uid#%8" dbIndexes="user_db[0-7]" tbRule="(#uid#.intdiv(8))%16" tbSuffix="alldb:[0,127]" isMaster="true">    
    </shard-dimension>  
  </table-shard-rule>
</router-rule>
```
上面例子中对user_db进行分库分表，分8个库，每个库16张分表，共128张表。

**router-rule**：router-rule下可以有多个表的分库分表规则。

&ensp;&ensp;**table-shard-rule**: 每个table-shard-rule表示一个表的分库分表规则。

- **table**属性表示逻辑表名（user_db就是在SQL中将要使用的表名）的分表配置

- **global**用于指定该表是小表，主要用于Join中的小表广播（后面会详细介绍），默认填false；

- **generatedPK**并不是分表的表主键，而是一个字段要求必须在全表内是唯一并带有唯一索引，上面例子中是uid，generatePK主要用于辅维度同步（如果没有辅维度的同步服务，这个字段没有特殊要求）。可以配置多个字段，形如a+b+c。zebra从主维度到辅维度的同步是通过zebra同步任务来进行的，zebra同步任务是根据puma拉取的主维度的binlog来判断数据是否发生改变，当主维度上有数据产生变化时，puma将binlog发送给zebra同步任务，同步任务对binlog进行处理后生成sql对辅维度进行dml操作，如果dml是insert语句且产生了唯一键冲突，或dml是update或delete语句，此时同步任务会根据配置的generatedPK对辅维度进行更新操作（即生成sql为update xxx set xxx where uid=?）。

**shard-dimension**: 分库分表维度，每个维度中配置一个按某些字段（shardkey）进行分表的规则。每个表的规则可以有多个维度规则，该例中仅有单维度。

- **isMaster**: 主维度标志，如果只有一个维度，isMaster设成true。

- **是否需要同步**：辅维度中的同步标识，如果辅维度需要同步则设成true（需要同步的辅维度目前仅支持平台配置且辅维度同步需要另配解析及同步服务）。

- **主维度和辅维度**：主维度是默认可写的维度，每个表的规则中只能有一个主维度。多数情况下可能只需要一个维度，zebra-api在启动的时候解析规则配置，如果只配了一个维度，不管这个维度是否设置了isMaster都会默认设置成主维度(建议只有一个维度也设置成主维度)。有时候只有主维度可能无法满足用户的查询需求，比如某些场景下业务设置主维度根据UserId进行分表，但是有时查询的时候SQL不会带UserId而是根据OrderId查询，因为没有UserId的值，zebra-api无法进行准确的路由而只能全表扫描，性能会受到比较大的影响，这时候就可能用到辅维度。辅维度的配置有两种情况：一是主维度和辅维度用的实际是同一张物理表（比如辅维度分表键实际包含了主维度分表键），即根据主维度规则进行路由和根据辅维度规则进行路由的结果是完全相同的一张物理表、映射到同一行上，这种情况下可以只添加一个辅维度配置即可。二是根据主维度规则进行路由和根据辅维度规则进行路由的结果完全不同，这时候主维度和辅维度在物理上是不同的两套表，需要配置同步任务，将主维度的数据以binlog的形式同步到辅维度上，简单的说就是拿到主维度的数据然后根据辅维度的规则再写入到另一张表里，查询的时候如果是根据主维度分表键查就会到主维度的表里查，如果是根据辅维度的分表键查就会落到辅维度的表里。因为同步会有一定的延迟，需要谨慎使用，目前多用于运营库。

- **dbRule**: 指定库名的路由规则表达式。zebra会解析出SQL中#uid#维度和值，并将该值带入该表达式计算出最终落到的数据库的index。支持多个字段组成的单维度。其中dbRule是groovy脚本，理论上可以支持任何逻辑（注意：dbRule和tbRule算出的是个索引而非后缀！zebra路由的基本原理及自定义规则配置可以参考 分库分表规则原理及自定义配置）

- **dbIndexes**: 指定所有拆分的库的GroupDataSource的jdbcRef（如果使用远程配置的规则，这里的jdbcRef是真实分库的JdbcRef，如果使用本地XML配置，这里指DataSourcePool里对应的key）。zebra会将计算出的index带入该表达式，得出最终落到的数据库的jdbcRef值。dbIndexes可以有以下几种等价的写法，它们的index都是从0开始按照写的顺序呢进行排列。（参考 分库分表规则dbIndexes及tbSuffix配置）

- **dbIndexes**: 指定所有拆分的库的GroupDataSource的jdbcRef（如果使用远程配置的规则，这里的jdbcRef是真实分库的JdbcRef，如果使用本地XML配置，这里指DataSourcePool里对应的key）。zebra会将计算出的index带入该表达式，得出最终落到的数据库的jdbcRef值。dbIndexes可以有以下几种等价的写法，它们的index都是从0开始按照写的顺序呢进行排列。（参考 分库分表规则dbIndexes及tbSuffix配置）
```
user_db[0-7]         user_db0,user_db1,user_db2,user_db3,user_db4,user_db5,user_db6,user_db7 
                     welife0,welife[1-6],welife7
```

- **tbRule**: 指定是分表的路由规则表达式。zebra会解析出SQL中#uid#维度和值，并将该值带入该表达式计算出最终落到的数据库中表名的后缀index。支持多个字段组成的单维度。例如下面的表达式，zebra会解析SQL，得到#bid#和#uid#两个值带入表达式得出index。其中bRule都是groovy脚本，理论上可以支持任何逻辑。

```
(crc32(md5(#bid# + "_" + #uid#))).toLong()%10
```
- **tbSuffix**: 是表的后缀命名规则，解析后会生成一个物理表名的链表。

**注意**

1.是否需要辅助维度同步的尽量在上线前考虑清楚，提前通知我们，原则上不支持中间添加维度。因为辅助维度是通过binlog同步的方式实现的，mysql实例上会定期清空binlog，当磁盘空间不足时binlog也会被清除，因此尽量在上线前决定是否使用辅维度。若中途添加则历史数据需自行处理。

2.generatedPK必须要是一个带有唯一索引的全局唯一键，没有的请添加。原因见generatedPK用途。同步任务设计中binlog根据特殊需求是允许被重复读取的，如果没有唯一索引意味着数据可能会产生重复。

3.主维度和辅助维度尽量不要放在同一个数据库集群上。在同一个实例上puma在读取binlog的时候会读取多份，然后过滤，效率低下。而且在数据迁移时会对主维度读写造成压力。

4.如果是在平台上配置，为了防止业务误操作带来的影响，分库分表规则修改后需要重启应用机器才会生效。

## 4.2 分库分表路由的基本原理
ShardDataSource在启动时会解析物理库索引(dbIndexes)和表名后缀(tbSuffix)，然后生成一个库和表的链表。比如在上面的例子中，解析welife[0-7]会得到welife0、welife1、......、welife7共8个分库的JdbcRef(如果使用本地配置，配置里应是dataSourcePool里的key)。对于alldb[0,127]，是指在8个分库中每个库都有16张分表，分表后缀递增。所以解析完库和表的配置后可以得到这样一个链表：
![](./image/zebra-shard-fundamental.png)
一共welife0、welife1、......、welife7等8个分库，每个库都有16张表，表名后缀按库递增。

对于库和表的路由规则，ShardDataSource会各生成一个对应GroovyObject，比如对于上面的#uid#%8和(#uid#).intdiv(8)%16，会动态生成两个用于路由的对象，并且会将#uid#替换成从参数map查找的对应字段：
```
// dbRuleclass 
RuleEngineBaseImpl extends RuleEngineBase{  
  Object execute(Map context) {    
    context.get("uid")%8  
  }
}
// tbRuleclass 
RuleEngineBaseImpl extends RuleEngineBase{  
  Object execute(Map context) {    
    context.get("uid").intdiv(8)%16  
  }
}
```
简单的说，ShardDataSource在进行路由时会根据库和表的路由规则计算出一个索引（注意：这里是索引，不是后缀），然后拿这个索引到库和表的链表中寻找对应下标的物理库和物理表，在进行表的路由时，最终算的是某个确定的库上的第几个表，因此在tbRule的配置里，计算结果是根据dbRule找中的某个库中的某个表的索引。例如当uid = 17时，#uid#%8=1，(#uid#).intdiv(8)%16=2，所以会路由到welife1的表welife_users18中。
了解了ShardDataSource路由的原理后，我们就可以很容易的根据需求定制路由规则，具体可以参考[分库分表规则原理及自定义配置](https://github.com/Meituan-Dianping/Zebra/wiki/%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%E8%A7%84%E5%88%99%E5%8E%9F%E7%90%86%E5%8F%8A%E8%87%AA%E5%AE%9A%E4%B9%89%E9%85%8D%E7%BD%AE)。
注意：如果使用shardByMonth及shardById等内置range分表函数配置略有不同，但基本原理类似，可以参考[按时间或Id范围分表的内置函数]()。

## 4.3 分库分表的Join
一般情况下，分库分表后，就不能再和单表一样进行Join了，目前zebra支持以下两种情况的Join。
### 4.3.1 小表广播
适用在一些配置表，或者一般不怎么变更的小表上，然后分表需要和这个小表进行Join。对于小表需要在每个分库上复制一个，所有对这张表的Join就会变成单库Join了。另外，对于这张表的任何变更，zebra后端会使用binlog的方式自动同步到每一个分库上去。所以这种方式叫做小表广播。

注意：小表广播需要自行配置同步服务！
### 4.3.2 Binding Table
适用在若干个分表上进行Join，前提是这些分表的分表逻辑都是一样的，意味着所有的Join都可以在同一个数据库上进行。

比如：表a和表b同时都要分表，而且都是使用UserID进行分表，分表的个数和分库的个数都是一样的。

## 4.4 常见案例
**本地化配置例子**

a. DataSource配置：
```
<bean id="gds0" class="com.dianping.zebra.group.jdbc.GroupDataSource" destroy-method="close" init-method="init">  
  <property name="jdbcRef" value="testdb0"/>  <property name="poolType" value="hikaricp"/>  
  ...</bean>
<bean id="gds1" class="com.dianping.zebra.group.jdbc.GroupDataSource" destroy-method="close" init-method="init">
  <property name="jdbcRef" value="testdb1"/>
  <property name="poolType" value="hikaricp"/>  
  ...</bean> 
<bean id="shardds" class="com.dianping.zebra.shard.jdbc.ShardDataSource" init-method="init" destroy-method="close">   
  <property name="dataSourcePool">      
    <map>     
      <!-- 注意：dataSourcePool中配置的key为小写且全局唯一的 -->         
      <entry key="id0" value-ref="gds0"/>          
      <entry key="id1" value-ref="gds1"/>      
    </map>    
  </property>   
  <property name="routerFactory">      
    <bean class="com.dianping.zebra.shard.router.builder.XmlResourceRouterBuilder">         
      <constructor-arg value="xxx/router-rule.xml"/>      
    </bean>   
  </property>   
  <!--业务自行调整并发查询的线程池参数 -->   
  <property name="parallelCorePoolSize" value="16" />   
  <!--业务自行调整并发查询的线程池参数 -->   
  <property name="parallelMaxPoolSize" value="32" />   
  <!--业务自行调整并发查询的线程池参数 -->   
  <property name="parallelWorkQueueSize" value="500" />   
  <!--业务自行调整逻辑SQL在线程池里面的超时时间，可以在beta环境设置的大一点 -->   
  <property name="parallelExecuteTimeOut" value="3000" />
</bean>
```
注意：分库的数据源可以使用GroupDatasource或SingleDataSource，dataSourcePool中key必须为小写且全局唯一。

b. 规则配置 (router-rule.xml) 
规则配置可参考[分库分表规则原理及自定义配置、按时间或Id范围分表的内置函数]()等。

```
<?xml version="1.0" encoding="UTF-8"?>
<router-rule>  
  <table-shard-rule table="TestTable">    
    <shard-dimension dbRule="#Id#.intdiv(2)%2"
                     <!--如果是本地配置的规则，dbIndexes内用的是dataSourcePool的key-->      
    		     dbIndexes="id[0-1]"         
    		     tbRule="#Id#%2"       
    		     tbSuffix="everydb:[0,1]"      
    		     isMaster="true">    
    </shard-dimension>  
  </table-shard-rule></router-rule>
```
# 5.注意事项！！
**数据源配置相关**

**1.配置中有关并发的等属性(parallelxxx)是什么意思?**

ShardDataSource配置中以parallel开头的属性主要用于修改SQL执行时线程池的配置（注意和连接池的区别）。该线程池是在ShardDataSource执行SQL时，如果路由结果不是单表而是多个库或多个表，这时会将SQL扔到线程池里执行，默认按库并行，单库内SQL串行。具体参数需要业务根据实际情况自行调整。

**2.如何在ShardDataSource上配置连接池属性?**

在2.9.8及以上版本中，ShardDataSource里可以配置连接池属性，属性名称及配置方式与GroupDatasource形同（zebra接入指南），ShardDataSource会将参数传递给内部所有GroupDatasource。

**3.如何避免全表扫问题？**

对于select、update及delete语句，若SQL中没有带shardKey的where条件同时没用API的方式路由或shardKey是大于小于等无法进行精确路由的条件（range分表略有不同），这时会扫描所有的分表来查找或更新所有符合条件的数据。因此对于因业务SQL错误而造成update、delete全表扫可能会导致严重的后果。如果希望禁止所有update、delete的全表扫可以参考 禁止全表写入的配置。

**规则配置相关**

**1.主辅维度的使用**

主维度只有一个，可读可写；辅维度可根据需求选配，只能读（主辅维度说明参考4.1）。Insert语句必须带有主维度的shardKey，辅维度的select需要带辅维度的shardKey且不能带主维度的。

**2.分表但是不分库的情况如何配置？**

有时业务可能只分表而不分库，且在这个库中可能还有单表。默认情况下，使用ShardDataSource访问单表也需要配置规则，实际使用起来会很麻烦，因此针对这种情况做了部分优化 不分库只分表情况下默认路由策略。

**3.SQL中不带分表键怎么办？**

某些特殊情况下，shardKey可能不在业务表中而是用户额外指定的值，或者需要执行的SQL中可能不会带有对应的shardKey但希望能路由到某个指定表上执行，这时可以参考API的方式指定shardKey zebra的API指南。

**eg:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<router-rule>  
  <table-shard-rule table="welife_users" global="false" generatedPK="uid">    
    <shard-dimension dbRule="#uid#%8"       
                     dbIndexes="welife[0-7]"       
                     tbRule="(#uid#.intdiv(8))%16"       
                     tbSuffix="alldb:[0,127]"      
                     isMaster="true">    
    </shard-dimension>  
  </table-shard-rule>
</router-rule>
```

## dbIndexes配置

dbIndexes主要用于配置分库，ShardDataSource初始化时会根据配置解析出一个库的列表，在SQL路由时根据dbRule算出index，到列表内查找对应位置的db。

dbIndexes配置中指定所有分库的GroupDataSource的jdbcRef（如果使用平台配置的规则，这里的jdbcRef是真实分库的JdbcRef，如果使用本地XML配置，这里指DataSourcePool里对应的key）。例如上面例子中的dbIndexes可以有以下几种等价的写法，它们的index都是从0开始按照写的顺序呢进行排列：

```
1. welife[0-7]                                                     // 注意中间是‘-’，是‘,’
2. welife0,welife1,welife2,welife3,welife4,welife5,welife6,welife7 // 多个JdbcRef间用‘,’分隔
3. welife0,welife[1-6],welife7
```

## tbSuffix配置

是表的后缀命名规则，在逻辑表名后面加上配置的后缀得到所有物理分表的表名，目前有**alldb**和**everydb**及**自定义配置**。

1.**alldb**

每个分库上分表数量相同，但后缀递增。例如上面配置中分8个库，每个库16张表，逻辑表名为welife_users，则对应物理表：

```
alldb:[0,127]   // 注意与dbIndexes不同，括号内用’,‘分隔而非’-‘

// 对应的库和表如下
welife0: welife_users0,welife_users1,welife_users2, ......, welife_users15
welife1: welife_users16,welife_users17,welife_users18, ......, welife_users31
......
welife7: welife_users112,welife_users113,welife_users114, ......, welife_users127
```

2.**everydb**

与alldb类似，但每个分库中表名后缀是相同的

```
everydb:[0,15]    // 注意与dbIndexes不同，括号内用’,‘分隔而非’-‘

// 对应的库和表如下
welife0: welife_users0,welife_users1,welife_users2, ......, welife_users15
welife1: welife_users0,welife_users1,welife_users2, ......, welife_users15
......
welife7: welife_users0,welife_users1,welife_users2, ......, welife_users15
```

3.**自定义配置**

目前自定义配置支持两种形式：**jdbcRef:[a,b,c...]**和**jdbcRef:{suffix0,sufix9}**（若是平台配置的规则，jdbcRef应使用真实库的JdbcRef，若是本地XML配置的规则，jdbcRef应使用对应的key）

a. **jdbcRef:[a,b,c...]  ===>** logicalTable+a, logicalTable+b, logicalTable+c, ......。中括号内可以配置$，表示分表名和逻辑表名相同 。例如某规则中有testdb01这个JdbcRef，逻辑表为testTable, 对应库上的tbSuffix配置为 testdb01:[\_0,\_1,_2]，解析后的结果：

```
testTable_0,testTable_1,testTable_2
```

b. **jdbcRef:{suffix0,suffix9}**   批量配置，生成表格式：logicalTable+suffix+index0, logicalTable+suffix+index1, ......

**注意：这种批量配置无法区分日期，比如配置是jdbcref:{_201801,_201902}，会解析成102张表而不是按月份排列的14张表！！**

**eg.**  逻辑表*名为abc，ref1和ref2表示规则中dbIndexes里配的某个JdbcRef（若是本地配置应为DataSourcePool中配置的key)*

| 配置                                          | 解析后的表                                                   |
| --------------------------------------------- | ------------------------------------------------------------ |
| ref1:[_a,_b,_c]                               | 库1（ref1）：abc_aa, abc_bb，abc_c                           |
| ref1:[0,2]                                    | 库1（ref1）：abc0,  abc2                                     |
| ref1:[_201501,_201502]&ref2:[_201503]         | 库1（ref1）: abc_201501, abc_201502        库2（ref2）: abc_201503 |
| ref1:[_0,_1]&ref2:[$,_3]                      | 库1（ref1）: abc_0, abc_1         库2（ref2）: abc, abc_3    |
| ref1:[$]                                      | 库1（ref1）: abc                                             |
| ref1:[_0,_1,_3]&ref1:[$]                      | 库1（ref1）: abc_0, abc_1, abc_3, abc                        |
| ref1:{_bak0,_bak3}                            | 库1（ref1）：abc_bak0, abc_bak1, abc_bak2, abc_bak3          |
| ref1:{_201801,_201803}&ref2:{_201901,_201902} | 库1（ref1）：abc_201801, abc_201802, abc_201803                           库2（ref2）：abc_201901, abc_201902 |

4.**多个配置混合使用**

alldb或everydb可以与自定义配置混合使用，顺序解析，规则间以&分隔，**表的顺序以配置为准**。

**eg.**  *假如有两个库ref1和ref2（dbIndexes: ref1,ref2），且逻辑表名为abc*

| 示例                         | 结果                                                         |
| ---------------------------- | ------------------------------------------------------------ |
| ref1:[$]&everydb:[_0,_1]     | 库1(ref1): abc, abc_0, abc_1        库2(ref2): abc_0, abc_1  |
| ref1:[$]&alldb:[_0,_3]       | 库1(ref1): abc, abc_0, abc_1        库2(ref2): abc_2, abc_3  |
| ref1:[$,_x0]&everydb:[_0,_1] | 库1(ref1): abc, abc_x0, abc_0,abc_1        库2(ref2): abc_0, abc_1 |
| everydb:[_0,_1]&ref1:[$]     | 库1(ref1): abc_0, abc_1, abc        库2(ref2): abc_0, abc_1  |
| alldb:[_0,_3]&ref1:[$]       | 库1(ref1): abc_0, abc_1, abc        库2(ref2): abc_2, abc_3  |

