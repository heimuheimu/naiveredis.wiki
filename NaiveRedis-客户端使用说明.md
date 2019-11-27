# Log4J 配置
```
# Redis 根日志
log4j.logger.com.heimuheimu.naiveredis=WARN, NAIVEREDIS
log4j.additivity.com.heimuheimu.naiveredis=false
log4j.appender.NAIVEREDIS=org.apache.log4j.DailyRollingFileAppender
log4j.appender.NAIVEREDIS.file=${log.output.directory}/naiveredis/naiveredis.log
log4j.appender.NAIVEREDIS.encoding=UTF-8
log4j.appender.NAIVEREDIS.DatePattern=_yyyy-MM-dd
log4j.appender.NAIVEREDIS.layout=org.apache.log4j.PatternLayout
log4j.appender.NAIVEREDIS.layout.ConversionPattern=%d{ISO8601} %-5p [%F:%L] : %m%n

# Redis 连接信息日志
log4j.logger.NAIVEREDIS_CONNECTION_LOG=INFO, NAIVEREDIS_CONNECTION_LOG
log4j.additivity.NAIVEREDIS_CONNECTION_LOG=false
log4j.appender.NAIVEREDIS_CONNECTION_LOG=org.apache.log4j.DailyRollingFileAppender
log4j.appender.NAIVEREDIS_CONNECTION_LOG.file=${log.output.directory}/naiveredis/connection.log
log4j.appender.NAIVEREDIS_CONNECTION_LOG.encoding=UTF-8
log4j.appender.NAIVEREDIS_CONNECTION_LOG.DatePattern=_yyyy-MM-dd
log4j.appender.NAIVEREDIS_CONNECTION_LOG.layout=org.apache.log4j.PatternLayout
log4j.appender.NAIVEREDIS_CONNECTION_LOG.layout.ConversionPattern=%d{ISO8601} %-5p : %m%n

# Redis 错误信息日志，不打印错误堆栈
log4j.logger.NAIVEREDIS_ERROR_LOG=ERROR, NAIVEREDIS_ERROR_LOG
log4j.additivity.NAIVEREDIS_ERROR_LOG=false
log4j.appender.NAIVEREDIS_ERROR_LOG=org.apache.log4j.DailyRollingFileAppender
log4j.appender.NAIVEREDIS_ERROR_LOG.file=${log.output.directory}/naiveredis/error.log
log4j.appender.NAIVEREDIS_ERROR_LOG.encoding=UTF-8
log4j.appender.NAIVEREDIS_ERROR_LOG.DatePattern=_yyyy-MM-dd
log4j.appender.NAIVEREDIS_ERROR_LOG.layout=org.apache.log4j.PatternLayout
log4j.appender.NAIVEREDIS_ERROR_LOG.layout.ConversionPattern=%d{ISO8601} : %m%n

# Redis 慢查日志，打印执行时间过慢的操作
log4j.logger.NAIVEREDIS_SLOW_EXECUTION_LOG=INFO, NAIVEREDIS_SLOW_EXECUTION_LOG
log4j.additivity.NAIVEREDIS_SLOW_EXECUTION_LOG=false
log4j.appender.NAIVEREDIS_SLOW_EXECUTION_LOG=org.apache.log4j.DailyRollingFileAppender
log4j.appender.NAIVEREDIS_SLOW_EXECUTION_LOG.file=${log.output.directory}/naiveredis/slow_execution.log
log4j.appender.NAIVEREDIS_SLOW_EXECUTION_LOG.encoding=UTF-8
log4j.appender.NAIVEREDIS_SLOW_EXECUTION_LOG.DatePattern=_yyyy-MM-dd
log4j.appender.NAIVEREDIS_SLOW_EXECUTION_LOG.layout=org.apache.log4j.PatternLayout
log4j.appender.NAIVEREDIS_SLOW_EXECUTION_LOG.layout.ConversionPattern=%d{ISO8601} : %m%n
```

# Spring 配置
## Redis 普通模式集群客户端，使用一致性 Hash 算法进行分发
```xml
    <!-- Redis 一致性 Hash 分发集群客户端，Redis 操作超时时间默认为 5 秒，最小压缩字节数默认为 64 KB，Redis 操作过慢最小时间默认为 50 毫秒，心跳检测时间默认为 30 秒 -->
    <bean id="redisClient" class="com.heimuheimu.naiveredis.spring.SimpleRedisClusterClientFactory" destroy-method="close">
        <constructor-arg index="0" value="127.0.0.1:6379,127.0.0.1:6380" /> <!-- Redis 地址数组 -->
        <constructor-arg index="1">
            <!-- 在 Redis 服务不可用时进行实时通知 -->
            <bean class="com.heimuheimu.naiveredis.facility.clients.NoticeableDirectRedisClientListListener">
                <constructor-arg index="0" value="your-project-name" /> <!-- 当前项目名称 -->
                <constructor-arg index="1" ref="notifierList" /> <!-- 报警器列表，报警器的信息可查看 naivemonitor 项目 -->
            </bean>
        </constructor-arg>
    </bean>
```

## Redis Master-Slave 模式集群客户端
```xml
    <!-- Redis Master-Slave 模式集群客户端，Redis 操作超时时间默认为 5 秒，最小压缩字节数默认为 64 KB，Redis 操作过慢最小时间默认为 50 毫秒，心跳检测时间默认为 30 秒 -->
    <bean id="redisClient" class="com.heimuheimu.naiveredis.spring.SimpleRedisReplicationClientFactory" destroy-method="close">
        <constructor-arg index="0" value="127.0.0.1:6379" /> <!-- Redis Master 地址-->
        <constructor-arg index="1" value="127.0.0.1:6380,127.0.0.1:6381" /> <!-- Redis Slave 地址数组-->
        <constructor-arg index="2">
            <!-- 在 Redis 服务不可用时进行实时通知 -->
            <bean class="com.heimuheimu.naiveredis.facility.clients.NoticeableDirectRedisClientListListener">
                <constructor-arg index="0" value="your-project-name" /> <!-- 当前项目名称 -->
                <constructor-arg index="1" ref="notifierList" /> <!-- 报警器列表，报警器的信息可查看 naivemonitor 项目 -->
            </bean>
        </constructor-arg>
    </bean>
```

## Redis Cluster 模式集群客户端
```xml
    <!-- Redis Cluster 模式集群客户端，Redis 操作超时时间默认为 5 秒，最小压缩字节数默认为 64 KB，Redis 操作过慢最小时间默认为 50 毫秒，心跳检测时间默认为 30 秒，默认不启用 Slave 节点 -->
    <bean id="redisClient" class="com.heimuheimu.naiveredis.spring.StandardRedisClusterClientFactory" destroy-method="close">
        <constructor-arg index="0" value="127.0.0.1:6379,127.0.0.1:6380" /> <!-- 部分 Redis Cluster 地址数组 -->
        <constructor-arg index="1">
            <!-- 在 Redis 服务不可用时进行实时通知 -->
            <bean class="com.heimuheimu.naiveredis.facility.clients.NoticeableDirectRedisClientListListener">
                <constructor-arg index="0" value="your-project-name" /> <!-- 当前项目名称 -->
                <constructor-arg index="1" ref="notifierList" /> <!-- 报警器列表，报警器的信息可查看 naivemonitor 项目 -->
            </bean>
        </constructor-arg>
    </bean>
```

# Falcon 监控 Spring 配置
```xml
    <!-- 监控数据采集器列表 -->
    <util:list id="falconDataCollectorList">
        <!-- Redis 客户端监控数据采集器 -->
        <bean class="com.heimuheimu.naiveredis.monitor.falcon.ClusterDataCollector" />
        <bean class="com.heimuheimu.naiveredis.monitor.falcon.CompressionDataCollector" />
        <bean class="com.heimuheimu.naiveredis.monitor.falcon.ExecutionDataCollector" />
        <bean class="com.heimuheimu.naiveredis.monitor.falcon.SocketDataCollector" />
        <bean class="com.heimuheimu.naiveredis.monitor.falcon.ThreadPoolDataCollector" />
    </util:list>
    
    <!-- Falcon 监控数据上报器 -->
    <bean id="falconReporter" class="com.heimuheimu.naivemonitor.falcon.FalconReporter" init-method="init" destroy-method="close">
        <constructor-arg index="0" value="http://127.0.0.1:1988/v1/push" /> <!-- Falcon 监控数据推送地址 -->
        <constructor-arg index="1" ref="falconDataCollectorList" />
    </bean>
```