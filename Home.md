Monetdb的2PC的改造是参考greenplum的segment Postgres，结合monetdb本身的事务机制，分四层实现的，使monetdb能作为GP的segment代替Postgres作为RM端，配合GP的TM端实现完整的分布式事务。

四层分别为：

1、命令解析交互层（dtm）
总入口函数 performMonetdbDtxProtocolCommand
   共 17个command，15个接口

   DTX_PROTOCOL_COMMAND_STAY_AT_OR_BECOME_IMPLIED_WRITER
   DTX_PROTOCOL_COMMAND_ABORT_NO_PREPARED
   DTX_PROTOCOL_COMMAND_PREPARE
   DTX_PROTOCOL_COMMAND_ABORT_SOME_PREPARED
   DTX_PROTOCOL_COMMAND_COMMIT_PREPARED
   DTX_PROTOCOL_COMMAND_ABORT_PREPARED
   DTX_PROTOCOL_COMMAND_RETRY_COMMIT_PREPARED
   DTX_PROTOCOL_COMMAND_RETRY_ABORT_PREPARED
   DTX_PROTOCOL_COMMAND_RECOVERY_COMMIT_PREPARED
   DTX_PROTOCOL_COMMAND_RECOVERY_ABORT_PREPARED
   DTX_PROTOCOL_COMMAND_SUBTRANSACTION_BEGIN_INTERNAL
   DTX_PROTOCOL_COMMAND_SUBTRANSACTION_ROLLBACK_INTERNAL
   DTX_PROTOCOL_COMMAND_SUBTRANSACTION_RELEASE_INTERNAL
   //these four string cmd
   BEGIN
   SAVEPOINT
   ROLLBACK TO
   RELEASE SAVEPOINT

   monetdbAbortOutOfAnyTransaction
   performMonetdbDtxProtocolPrepare
   performMonetdbDtxProtocolAbortPrepared
   performMonetdbDtxProtocolCommitPrepared
   performMonetdbDtxProtocolRetryCommitPrepared
   performMonetdbDtxProtocolRetryAbortPrepared
   performMonetdbDtxProtocolRecoveryCommitPrepared
   performMonetdbDtxProtocolRecoveryAbortPrepared
   doQEDistributedExplicitBegin  //ExplicitBegin
   doQEDistributedSavepoint   // Savepoint
   doQEDistributedRollback    // Rollback to Savepoint 
   doQEDistributedRelease     // RELEASE Savepoint 
   doQEDistributedCheckpoint

   setupMonetdbQEDtxContext   //同步上下文信息
   doQEDistributedSetAutoCommit  //设置自动提交

2、mvc层－－连接代理层
   Monetdb用于处理连接的层，每个数据库连接对应一个mvc实例，包括session、缓存的sql信息等，此处只说事务相关的
   
 
3、sql_trans层－－事务执行层
   

4、日志层


两阶段自动化测试
#define CRASH_BEFORE_PREPARED 1
#define CRASH_AFTER_PREPARED  2
#define CRASH_BEFORE_COMMIT_PREPARED 3
#define CRASH_AFTER_COMMIT_PREPARED 4
#define HANG_BEFORE_PREPARED 5
#define HANG_AFTER_PREPARED  6
#define HANG_BEFORE_COMMIT_PREPARED 7
#define HANG_AFTER_COMMIT_PREPARED 8


只是把2PC改造的主体文件上传了，其他的细节改造未上传。