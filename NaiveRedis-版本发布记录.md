### V1.1
#### 新增特性：
1. 新增 [NaiveRedisRawStorageClient](https://heimuheimu.github.io/naiveredis/api/v1.1/com/heimuheimu/naiveredis/NaiveRedisRawStorageClient.html) 客户端。
2. 支持 Redis Cluster 模式集群客户端。
3. 支持 Redis PUB/SUB 操作。
4. 支持 Redis 分布式锁。

#### Bug 修复：
1. RedisChannel: 当 SocketConfiguration 中的 sendBufferSize 为 null 时，不再抛出 NullPointerException 异常，使用 64KB 默认值。
2. RedisClientMethod: 更正 REMOVE_FROM_LIST 方法名称错误。
3. AbstractRedisClusterClient: 更正 "AbstractRedisClusterClient#internalMultiGet(Set<String> keySet, RedisClientMethod method)" 方法名称错误。
4. DirectRedisClientList: 修复当 DirectRedisClientList 关闭后，仍有对当前已断开的 DirectRedisClient 进行恢复的错误。

