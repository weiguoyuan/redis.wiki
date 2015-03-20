
摘自redis手册 源地址 http://www.cnblogs.com/stephen-liu74/archive/2012/03/12/2348935.html

     命令手册 http://redis.readthedocs.org/en/latest/     

1 redis 一个连接可以对应不同的数据库。Redis中的数据库是通过数字来进行命名的，缺省情况下打开的数据库为0。如果程序在运行过程中打算切换数据库，可以使用Redis的　　select命令来打开其他数据库，如select 1。

2 Redis 会参照当前数据库中数据被修改的数量，在达到一定的阈值后会将数据库的快照存储到磁盘上，这一点我们可以通过配置文件来设定该阈值。通常情况下，我们也可以将 Redis 设定为定时保存。如当有 1000 个以上的键数据被修改时， Redis 将每隔 60 秒进行一次数据持久化操作。缺省设置为，如果有 9 个或 9 个以下数据修改是， Redis 将每 15 分钟持久化一次。如果在内存快照被持久化到磁盘之前， Redis 所在的服务器出现宕机，那么这些未写入到磁盘的已修改数据都将丢失。为了保证数据的高可靠性， Redis 还提供了另外一种数据持久化机制--Append 模式。如果 Redis 服务器被配置为该方式，那么每当有数据修改发生时，都会被立即持久化到磁盘。

3 redis可以存储string list hash set 等数据类型的数据，key作为识别像名字一样，不同的应用要求可以选择适当的数据类型实现。

4 key-string 典型的 key-value形式存储，string可以是数字可以对起加减运算。Redis中最为基础的数据存储类型，它在Redis中是二进制安全的，这便意味着该类型可以接受任何格式的数据，如JPEG图像数据或Json对象描述信息等。在Redis中字符串类型的Value最多可以容纳的数据长度是512M。

基本操作命令，get key，mget 多个key key，set key value ，mset 多个key value，decr（incr）key 通过key实现value +1或-1（计数可用 value为数字），还有对字符串的一些操作求长度 替换等具体看上面手册。数据结构如下