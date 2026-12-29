## Redis学习

> 笔记来源于b站黑马程序员视频：[黑马程序员Redis入门到实战教程](https://www.bilibili.com/video/BV1cr4y1671t/?vd_source=d8addff5b9d6a5f90949ed65d5555a0f)

### 一、基础篇

#### 1.1 初识Redis

- **认识NoSQL**

> 非关系型数据库

SQL vs NoSQL：

1. SQL 结构化（表结构）vs 非结构化（键值型，KV可自定义，文档型，JSON存储，图类型，每个数据可看成一个节点）

2. SQL 关联的（表与表之间存在某种关联） vs 无关联的（多个JSON嵌套）
3. SQL 查询（语法固定，多种数据库可共用一套语法） vs 非 SQL （不同数据库有不同的语法）
4. SQL 满足ACID事务特性 vs NoSQL 无法完全满足ACID（base理论）

![image-20261224175154115](./assets/image-20261224175154115.png)

---

- **认识Redis**

Redis：一种基于内存的NoSQL数据库，以键值对的方式来存数据。

![image-20261224175905237](./assets/image-20261224175905237.png)

---

- **安装Redis**

没跟着视频安装到Linux服务器（centos），而是在docker安装了redis。

具体命令：

```
docker pull redis:7.4
docker run -d --name redis -p 127.0.0.1:6379:6379 -v redis-data:/data redis:7.4

# 其他常用命令
docker ps -a						# 查看所有容器
docker start redis					# 启动redis容器
docker exec -it redis redis-cli		# 进入redis客户端
```

| 参数                     | 作用                                 |
| ------------------------ | ------------------------------------ |
| `docker run`             | 创建并启动容器                       |
| `-d`                     | 后台运行                             |
| `--name redis`           | 指定容器名称                         |
| `-p 127.0.0.1:6379:6379` | 将容器端口映射到本机，限制为本机访问 |
| `-v redis-data:/data`    | 创建数据卷，保存 Redis 持久化文件    |
| `redis:7.4`              | 使用 Redis 7.4 镜像                  |

---



#### 1.2 Redis命令

- **Redis命令 - 数据结构**

![image-20261224183037170](./assets/image-20261224183037170.png)



- **Redis命令 - 通用命令**

![image-20261224184211938](./assets/image-20261224184211938.png)



- **Redis命令 - String类型**

![image-20261224201523756](./assets/image-20261224201523756.png)

常见命令如下：

![image-20261224202254997](./assets/image-20261224202254997.png)



- **Redis命令 - Key的层级**

<img src="./assets/image-20261224202927006.png" alt="image-20261224202927006" style="zoom:67%;" />

举例：

```
Key设置为： heima:user:1 / heima:product:1
```



- **Redis命令 - Hash类型**

![image-20261224203257278](./assets/image-20261224203257278.png)

![image-20261224203715091](./assets/image-20261224203715091.png)

】



- **Redis命令 - List类型**

![image-20261224204022792](./assets/image-20261224204022792.png)

![image-20261224204046071](./assets/image-20261224204046071.png)



- **Redis命令 - Set类型**

![image-20261224204852363](./assets/image-20261224204852363.png)

<img src="./assets/image-20261224205419262.png" alt="image-20261224205419262" style="zoom:67%;" />

】



**Redis命令 - SortedSet类型**

![image-20261224205609815](./assets/image-20261224205609815.png)

![image-20261224205637346](./assets/image-20261224205637346.png)

---



#### 1.3 Redis的Java客户端

- **客户端对比**

主要是以下三种客户端：

![image-20261229160905301](./assets/image-20261229160905301.png)

> Spring Data Redis相当于一个API，底层由Jedis和lettuce实现，所以后期直接学这个就等于学了这2个



- **Jedis快速入门**

<img src="./assets/image-20261229171010987.png" alt="image-20261229171010987" style="zoom:67%;" />

- **Jedis连接池**

![image-20261229172005840](./assets/image-20261229172005840.png)

<img src="./assets/image-20261229172106007.png" alt="image-20261229172106007" style="zoom:67%;" />



- **认识Spring Data Redis**

![image-20261229172454222](./assets/image-20261229172454222.png)

![image-20261229172752039](./assets/image-20261229172752039.png)

<img src="./assets/image-20261229173710545.png" alt="image-20261229173710545" style="zoom:67%;" />



- **RedisTemplate的RedisSerializer**

![image-20261229174852085](./assets/image-20261229174852085.png)

![image-20261229175107549](./assets/image-20261229175107549.png)



- **StringRedisTemplate**

![image-20261229180226536](./assets/image-20261229180226536.png)

![image-20261229180417905](./assets/image-20261229180417905.png)

<img src="./assets/image-20261229180939121.png" alt="image-20261229180939121" style="zoom:67%;" />



### 二、实战篇





