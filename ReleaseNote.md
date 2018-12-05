# ReleaseNote
*zebra-api和zebra-cat-client的版本保持同步,不会单独发布版本。  
*zebra-dao版本单库维护。

## 推荐版本
- zebra-api : 2.9.1  
- zebra-cat-client : 2.9.1  
- zebra-dao : 0.2.1  

## 最新版本
- zebra-api : 2.9.1  
- zebra-cat-client : 2.9.1  
- zebra-dao : 0.2.1  

***


### zebra-api/zebra-cat-client 2.9.1 (20181205)  
- [+] 增加底层连接池类型支持，新增druid, dbcp2, dbcp, hikaricp类型支持。
- [+] 内置基于zookeeper的配置中心，并提供相应SPI接口。
- [+] 支持本地化配置的就近路由。
- [+] 增加分布式ID生成器。
- [+] 支持binding-table和小表广播方式的join。
- [+] 分库分表支持Insert和Replace的批量操作。
- [+] 支持基于Range的分库。
- [+] 增加分库分表的打点并优化原有打点逻辑。
- [/] 优化强制走主(从)库逻辑。
- [/] 读写分离配置在刷新时只对修改的ds进行刷新。
- [/] 优化Zebra的配置格式。
- [/] 分库分表limit性能优化。
- [/] 清理无关依赖。

### zebra-dao 0.2.1 (20181205)  
- [+] 增加多数据源支持。
- [/] 修正抛出异常类型不正确的bug。
- [/] 修正使用过程中的一些bug。