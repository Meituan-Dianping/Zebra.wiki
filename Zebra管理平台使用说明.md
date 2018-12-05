# Zebra管理平台使用说明
## Before
- [Zebra管理平台库表及配置说明](https://github.com/Meituan-Dianping/Zebra/wiki/Zebra%E7%AE%A1%E7%90%86%E5%B9%B3%E5%8F%B0%E5%BA%93%E8%A1%A8%E7%BB%93%E6%9E%84%E5%8F%8A%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)

## 功能
管理平台主要提供3块配置功能:  
读写分离管理
分库分表管理  
zookeeper地址管理  
右上角为使用方式及文档
![](./image/home.png)

### 1.环境配置
进入环境管理页面可以对环境进行添加和删除操作, 环境配置将保存在zk中
![](./image/zkconfig.png)

### 2.读写分离配置
添加环境完成后进入读写分离页面,先选择使用环境
![](./image/group.png)

注册jdbcref,可以同时配置主从库信息,自动创建zebra配置
![](./image/group-register.png)

注册完成后点击详情进入管理页面
![](./image/group-info.png)

### 3.分库分表配置
进入管理页面,选择环境进行检索
![](./image/shard.png)

注册rulename, 填写完成后跳转到配置页面
怎样配置请参考wiki  
- [分库分表接入指南](https://github.com/Meituan-Dianping/Zebra/wiki/Zebra%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%E6%8E%A5%E5%85%A5)
![](./image/shard-config.png)

配置完成保存