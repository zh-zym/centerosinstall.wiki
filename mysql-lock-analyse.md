`show full processlist;`

`show status;`


`show OPEN TABLES where In_use = 1;`


`SELECT * FROM INFORMATION_SCHEMA.PROCESSLIST  t  where t.info is not null order by time desc;`


`SELECT * FROM INFORMATION_SCHEMA.PROCESSLIST  t  where t.info  is not null and t.info like '%# ticket 表相关字段%' order by time desc;`


`SELECT user, count(*) FROM INFORMATION_SCHEMA.PROCESSLIST  t group by user order by count(*) desc;`

`show global status like '%lock%';`

`show global status like 'Table%';`
`#查看等待锁的事务`
`SELECT * FROM INFORMATION_SCHEMA.INNODB_LOCK_WAITS;`
`#查看正在锁的事务`
`SELECT * FROM INFORMATION_SCHEMA.INNODB_LOCKS;`
`#innodb 日志`
`show engine innodb status;`

`SHOW ENGINE INNODB MUTEX;`
`#解锁表`
`unlock tables;`


`show status like 'innodb_row_lock%';`

`show global status like 'table_open_cache%';`


`SELECT * `
`FROM INNODB_LOCKS `
`WHERE LOCK_TRX_ID IN (SELECT BLOCKING_TRX_ID FROM INNODB_LOCK_WAITS);`

`SELECT r.trx_id waiting_trx_id,`
                `r.trx_mysql_thread_id waiting_thread,`
                `r.trx_query waiting_query,`
                `b.trx_id blocking_trx_id,`
                `b.trx_mysql_thread_id blocking_thread,`
                `b.trx_query blocking_query`
    `FROM information_schema.innodb_lock_waits w`
`INNER JOIN information_schema.innodb_trx b ON b.trx_id = w.blocking_trx_id`
`INNER JOIN information_schema.innodb_trx r ON r.trx_id = w.requesting_trx_id;b`