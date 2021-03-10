###  通过Redis完成收藏和点赞的设计
&emsp;&emsp;Redis是一个单线程的NoSQL数据库，主要是用来做数据缓存的，一般的大型网站的应用和数据库之间的那一层就是Redis。Redis的优点有很多，其一是响应速度非常快，它每秒可以执行大约 110 000 个写入操作，或者 81 000 个读操作，其速度远超数据库。如果存入一些常用的数据，就能有效提高系统的性能。其二是支持六种数据类型，它们分别是字符串、哈希结构、列表、集合、可排序集合和基数。比如对于字符串可以存入一些Java基础数据类型，哈希可以存储对象，列表可以存储 List 对象等。这使得在应用中很容易根据自己的需要选择存储的数据类型，方便开发。其三是它的操作都是原子的，所有 Redis 的操作都是原子的，从而确保当两个客户同时访问 Redis 服务器时，得到的是更新后的值（最新值）。在需要高并发的场合可以考虑使用 Redis 的事务，处理一些需要锁的业务等。

&emsp;&emsp;要实现收藏和点赞基本的设计思路大致分为两种，第一种是直接用mysql对收藏和点赞的数据进行存储，如图2所示。

![直接对数据进行持久化](https://img-blog.csdnimg.cn/20210309193124515.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MzU2OTA0,size_16,color_FFFFFF,t_70)

&emsp;&emsp;第二种则是利用点赞的业务特征来（点赞数为不重要的数据，可以接受数据的丢失）扔到redis中，然后异步刷回mysql对数据进行持久化，如图3所示。

![异步更新MySQL](https://img-blog.csdnimg.cn/20210310110504575.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MzU2OTA0,size_16,color_FFFFFF,t_70)