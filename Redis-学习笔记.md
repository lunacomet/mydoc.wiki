# Redis 特性

1. 使用键值数据存储
1. 易于部署
1. 内存占用少 (Redis自身)
1. 安全可靠

# Redis 基本数据类型

1. string (字符串)
1. hash (哈希)
1. list (列表)
1. set (集合)
1. zset (有序集合)

# Redis 安全性
可以设置密码验证，但是密码是明文保存在config文件中的，所以Redis的安全性主要是通过设置服务器访问限制来实现的

```
127.0.0.1:6379> CONFIG set requirepass "runoob"
OK
127.0.0.1:6379> CONFIG get requirepass
1) "requirepass"
2) "runoob"
```

# Redis 实践要点

1. 键的命名要有规范
分隔符，比如 ":", "/"

```
global:stationery 整数。用于存储计数器
stationery:{int} hash，为每种信纸类型存储高度、宽度和颜色
stationery:{int}:sheets 整数，为每件包裹中信纸张数
stationery:{int}:iventary 整数，存储仓库中可用于销售的整数
stationery:{int}:sales 有序集合，其中每个元素以销售的UNIX时间戳作为分值，以收到的价格作为值

```


