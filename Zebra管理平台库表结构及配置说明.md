##数据库

###库名

zebra

```sql
create database zebra;
```

###表名

JdbcRef

```sql
CREATE TABLE `Jdbcref` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `Jdbcref` varchar(128) NOT NULL DEFAULT '',
  `Status` int(11) DEFAULT NULL,
  `Env` varchar(64) DEFAULT NULL,
  `Owner` varchar(30) DEFAULT NULL,
  `Description` text DEFAULT NULL,
  `UpdateTime` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `UNIQUE_JDBCREF_ENV` (`Jdbcref`,`Env`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

Shard

```sql
CREATE TABLE `Shard` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `RuleName` varchar(64) DEFAULT NULL,
  `Status` int(11) DEFAULT NULL,
  `Env` varchar(64) DEFAULT NULL,
  `Owner` varchar(30) DEFAULT NULL,
  `Description` text COLLATE utf8mb4_unicode_ci,
  `UpdateTime` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `UNIQUE_RULENAME` (`RuleName`,`Env`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

ZookeeperConfig

```sql
CREATE TABLE `ZookeeperConfig` (
  `Id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `Host` varchar(64) DEFAULT NULL,
  `Description` text,
  `UpdateTime` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `Name` varchar(64) NOT NULL,
  PRIMARY KEY (`Id`),
  UNIQUE KEY `UNIQUE_NAME` (`Name`),
  UNIQUE KEY `UNIQUE_HOST` (`Host`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

## 配置中心

### Zookeeper

**读写分离**

Key:

```
zebra.group.${jdbcref}
```

Value:

```xml
<groupConfig>
    <SingleConfig>
        <name>${jdbcref}-n1</name>
        <writeWeight>1</writeWeight>
        <readWeight>0</readWeight>
        <active>1</active>
    </SingleConfig>
    <SingleConfig>
        <name>${jdbcref}-n2</name>
        <writeWeight>0</writeWeight>
        <readWeight>1</readWeight>
        <active>1</active>
    </SingleConfig>
    <SingleConfig>
        <name>${jdbcref}-n3</name>
        <writeWeight>0</writeWeight>
        <readWeight>1</readWeight>
        <active>1</active>
    </SingleConfig>
</groupConfig>
```

Key:

```
zebra.ds.${dsName}
```

Value:

```xml
 <dsConfig> 
    	<url>jdbc:mysql://127.0.0.1:3306/...</url>
    	<username>root</username>
    	<password>123456</password>
    	<driverClass>com.mysql.jdbc.Driver</driverClass>
    	<properties>idleConnectionTestPeriod=80&..</properties>
    	<active>true</active>
 </dsConfig>
```

分库分表

Key:

```
zebra.shard.${ruleName}
```

Value:

```xml
<tableShardConfigs>
    <tableShardConfig>
        <tableName>ZebraHaServerHeartbeat</tableName>
        <global>false</global>
        <dimensionConfigs>
            <dimensionConfig>
                <dbRule>#Id#.intdiv(8)%2</dbRule>
                <dbIndexes>zebramigrate[0-1]</dbIndexes>
                <tbRule>#Id#%8</tbRule>
                <tbSuffix>alldb:[0,15]</tbSuffix>
                <tbSuffixZeroPadding>false</tbSuffixZeroPadding>
                <isMaster>true</isMaster>
                <needSync>false</needSync>
            </dimensionConfig>
        </dimensionConfigs>
    </tableShardConfig>
</tableShardConfigs>
```