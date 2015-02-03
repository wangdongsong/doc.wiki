doc
===
#Oracle里的执行计划
## 如何查询执行计划

- explain plan命令
- DBMS_XPLAN包
- SQLPLUS中的AUTOTRACE开关
- 10046事件
- 010053事件
- AWR报告或Statspack报告
- 一些现成的脚本（如display_cursor_9i.sql等）

### xplain plan命令

explan plan for + 目标SQL;<br>
select * from table(dbms_xplan.display);

###DBMS_XPLAN包
DBMS_XPLAN一共有四种方式：

- select * from table(dbms_xplan.display);
- select * from table(dbms_xplan.display_cursor(null,null,'advanced'));
- select * from table(dbms_xplan.display_cursor('sql_id/hash_value', child_cursor_number, 'advanced'));
- select * from table(dbms_xplan.display)awr('sql_id'));

###UTOTRACE

SET AUTOTRACE {OFF|ON|TRACEOLNY} [EXPLAN]|STATISTICS]

###10046事件和tkprof命令

##Oracle里的常见执行计划

> 1、与表访问有关的执行计划

> > - TABLE ACCESS FULL 

> > - TABLE ACCESS BY USER ROWID or TABLE ACCESS BY INDEX ROWID

> 2、与B树索引相关的执行计划

> > - 与唯一索引对应的关键字：INDEX UNIQUE SCAN

> > - 与索引范围扫描对应的关键字：INDEX RANGE SCAN

> > - 与索引全扫描对应的关键字：INDEX FULL SCAN

> > - 与索引快速全扫描对应的关键字：INDEX FAST FULL SCAN

> > - 与索引跳跃式扫描对应的关键字：INDEX SKIP SCAN

> 3、与位图索引相关的执行计划

> > - 位图索引单键值扫描：BITMAP INDEX SINGLE VALUE

> > - 位图索引范围扫描:BITMAP INDEX RANGE SCAN

> > - 位图索引全扫描:BITMAP INDEX FULL SCAN

> > - 位图索引快速全扫描:BITMAP INDEX FAST FULL SCAN

> > - 位图按位与:BITMAP AND

> > - 位图按位或:BITMAP OR 

> > - 位图按位减:BITMAP MINUS
