Welcome to the elastic_search wiki!
![image](https://user-images.githubusercontent.com/12657295/198968356-a3945eb2-3155-44cc-ba3f-3ff5ade2d3fe.png)

![image](https://user-images.githubusercontent.com/12657295/198968480-325a81e0-dd80-4fe0-8cee-afb981bb28d3.png)
S中所有数据均衡的存储在集群中各个节点的分片中，会影响ES的性能、安全和稳定性， 所以很有必要了解一下它。

分片是什么？
简单来讲就是咱们在ES中所有数据的文件块，也是数据的最小单元块，整个ES集群的核心就是对所有分片的分布、索引、负载、路由等达到惊人的速度

实列场景：
假设 IndexA 有2个分片，我们向 IndexA 中插入10条数据 (10个文档)，那么这10条数据会尽可能平均的分为5条存储在第一个分片，剩下的5条会存储在另一个分片中。

和主流关系型数据库的表分区的概念有点类似，如果你比较熟悉关系型数据库的话。
-----------------------------------
©著作权归作者所有：来自51CTO博客作者香山上的麻雀的原创作品，请联系作者获取转载授权，否则将追究法律责任
ElasticSearch 分片(Shards)的详解
https://blog.51cto.com/u_15278282/4896656