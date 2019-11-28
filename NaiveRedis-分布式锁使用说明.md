# Log4J 配置
```
# Redis 分布式锁信息日志
log4j.logger.NAIVEREDIS_DISTRIBUTED_LOCK_LOG=INFO, NAIVEREDIS_DISTRIBUTED_LOCK_LOG
log4j.additivity.NAIVEREDIS_DISTRIBUTED_LOCK_LOG=false
log4j.appender.NAIVEREDIS_DISTRIBUTED_LOCK_LOG=org.apache.log4j.DailyRollingFileAppender
log4j.appender.NAIVEREDIS_DISTRIBUTED_LOCK_LOG.file=${log.output.directory}/naiveredis/distributed_lock.log
log4j.appender.NAIVEREDIS_DISTRIBUTED_LOCK_LOG.encoding=UTF-8
log4j.appender.NAIVEREDIS_DISTRIBUTED_LOCK_LOG.DatePattern=_yyyy-MM-dd
log4j.appender.NAIVEREDIS_DISTRIBUTED_LOCK_LOG.layout=org.apache.log4j.PatternLayout
log4j.appender.NAIVEREDIS_DISTRIBUTED_LOCK_LOG.layout.ConversionPattern=%d{ISO8601} %-5p [%F:%L] : %m%n
```

# Spring 配置
## 单例 Redis 分布式锁客户端
```xml
    <!-- 单例 Redis 分布式锁客户端，心跳检测时间默认为 30 秒 -->
    <bean id="singleInstanceLock" class="com.heimuheimu.naiveredis.lock.support.SingleInstanceLock" destroy-method="close">
        <constructor-arg index="0" value="127.0.0.1:6379" /> <!-- Redis 地址 -->
        <constructor-arg index="1">
            <!-- 在 Redis 分布式锁客户端不可用时进行实时通知 -->
            <bean class="com.heimuheimu.naiveredis.lock.support.NoticeableAutoReconnectRedisLockClientListener">
                <constructor-arg index="0" value="your-project-name" /> <!-- 当前项目名称 -->
                <constructor-arg index="1" ref="notifierList" /> <!-- 报警器列表，报警器的信息可查看 naivemonitor 项目 -->
            </bean>
        </constructor-arg>
    </bean>
```

## 使用 Redlock 算法实现的 Redis 分布式锁客户端
```xml
    <!-- 使用 Redlock 算法实现的 Redis 分布式锁客户端，心跳检测时间默认为 30 秒 -->
    <bean id="redlock" class="com.heimuheimu.naiveredis.lock.support.Redlock" destroy-method="close">
        <constructor-arg index="0" value="127.0.0.1:6379,127.0.0.1:6380,127.0.0.1:6381" /> <!-- Redis 地址数组，最小数量为 3 台 -->
        <constructor-arg index="1">
            <!-- 在 Redis 分布式锁客户端不可用时进行实时通知 -->
            <bean class="com.heimuheimu.naiveredis.lock.support.NoticeableAutoReconnectRedisLockClientListener">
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
        <!-- Redis 分布式锁客户端执行信息采集器 -->
        <bean class="com.heimuheimu.naiveredis.monitor.falcon.RedisLockClientDataCollector" />
        <!-- Redis 分布式锁信息采集器 -->
        <bean class="com.heimuheimu.naiveredis.monitor.falcon.RedisDistributedLockDataCollector" />
    </util:list>
    
    <!-- Falcon 监控数据上报器 -->
    <bean id="falconReporter" class="com.heimuheimu.naivemonitor.falcon.FalconReporter" init-method="init" destroy-method="close">
        <constructor-arg index="0" value="http://127.0.0.1:1988/v1/push" /> <!-- Falcon 监控数据推送地址 -->
        <constructor-arg index="1" ref="falconDataCollectorList" />
    </bean>
```

# 代码示例
```java
    public class UserCashService {
        
        @Autowired
        private UserCashDao userCashDao;
        
        @Autowired
        private RedisDistributedLock distributedLock;
        
        // 为指定用户增加现金
        public void addCash(long uid, int amount) {
            LockInfo lockInfo;
            try {
                lockInfo = distributedLock.tryLock("cash_lock_" + uid, 2000);
                if (lockInfo != null) {
                    // 获取分布式锁成功，执行业务逻辑
                    userCashDao.addCash(uid, amount);
                } else {
                    // 获取分布式锁失败，已被其它操作占用该锁，抛出异常
                    throw new IllegalStateException("too busy, try again please.");
                }
            } catch (RedisDistributedLockException ex) {
                // 获取分布式锁出现异常，比如 Redis 当前不可服务
                throw ex;
            } finally{
                // 释放分布式锁
                distributedLock.unlock(lockInfo);    
            }
        }
    }
```

# Falcon 上报数据项说明（上报周期：30秒）
## Redis 分布式锁数据项
 * naiveredis_distributed_lock_success_count/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁获取成功的次数
 * naiveredis_distributed_lock_fail_count/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁获取失败的次数
 * naiveredis_distributed_lock_error_count/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁获取异常的次数
 * naiveredis_distributed_unlock_success_count/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁释放成功的次数
 * naiveredis_distributed_unlock_error_count/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁释放异常的次数
 * naiveredis_distributed_avg_holding_time/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内释放成功的 Redis 分布式锁的平均被持有时间
 * naiveredis_distributed_max_holding_time/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内释放成功的单个 Redis 分布式锁的最大持有时间

## Redis 分布式锁客户端执行错误数据项
 * naiveredis_lock_client_illegal_argument/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁客户端获取锁时发生的参数不正确错误次数
 * naiveredis_lock_client_illegal_state/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁客户端获取锁时发生的管道或命令已关闭错误次数
 * naiveredis_lock_client_timeout/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁客户端获取锁时发生的超时错误次数
 * naiveredis_lock_client_redis_error/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁客户端获取锁时发生的 Redis 命令执行错误次数
 * naiveredis_lock_client_lock_exist/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁客户端获取锁时发生的锁已被占用错误次数
 * naiveredis_lock_client_unexpected_error/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁客户端获取锁时发生的预期外错误次数
 
## Redis 分布式锁客户端执行数据项
 * naiveredis_lock_client_tps/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁客户端每秒平均获取锁的次数
 * naiveredis_lock_client_peak_tps/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁客户端每秒最大获取锁的次数
 * naiveredis_lock_client_avg_exec_time/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁客户端单次获取锁的平均执行时间
 * naiveredis_lock_client_max_exec_time/module=naiveredis &nbsp;&nbsp;&nbsp;&nbsp; 30 秒内 Redis 分布式锁客户端单次获取锁的最大执行时间