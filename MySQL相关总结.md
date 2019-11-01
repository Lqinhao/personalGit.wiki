## MySQL数据导出：
	mysqldump -u root -p *** db tables > mysql.sql

## 唯一索引和联合索引的区别：
    唯一索引是指创建一个字段为索引，你在sql执行语句中带着这个字段作为查询条件的时候，数据库的内核引擎会根据散列排序算法去快速查找这条具体的信息；联合索引是把多个字段组合起来作为一个索引，这个联合索引的用途是 在你创建联合索引的时候，联合索引字段中，你把第一个字段带进来作为查询条件的话，联合索引是起作用的，如果你排除当初创建联合索引中的第一个字段，带其他字段的话，这个联合索引是失效的；打个比方，我现在是relation_id/tide_id/is_org创建了联合索引，如果我的SQL条件中带入了relation_id,其他字段带入也好，不带入也好，联合索引是有作用的，如果你不带relation_id,无论你用其他什么组合字段带入，这个联合索引是不会启用的
	

## MySQL server 8 连接navicat报错1251:
	MySQL 8 之前的版本中加密规则是mysql_native_password,而在mysql 8 之后,加密规则修改为caching_sha2_password;
	解决方法:
		1.升级navicat驱动; 
		2.把mysql用户登录密码加密规则还原成mysql_native_password.
	进入MySQL安装目录下打开命令行:
		使用原密码登录: mysql -u root -p ***;
		#修改加密规则: ALTER USER 'root'@'localhost' IDENTIFIED BY 'password' PASSWORD EXPIRE NEVER; 
		#更新用户密码: ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password'; 
		#刷新权限:  FLUSH PRIVILEGES;
			'root' 为自定义用户名; 'localhost' 指开放的连接ip地址; 'password' 指数据库具体连接密码
	
## 使用mybatis过程中出现的异常错误：
	1、org.apache.ibatis.executor.ExecutorException：A query was run and no Result Maps were found for the Mapped Statement 
	        原因分析：没有指定resultType导致
	
	2、java.lang.IllegalArgumentException: invalid comparison: java.util.Date and java.lang.String
	        解决方法： mybatis 3.3.0中对于时间参数进行比较时的一个bug. 如果将传入的时间类型参数与空字符串''进行对比判断则会引发异常. 所以在上面的代码中去该该判断, 只保留非空判断就正常了


## MySQL操作命令：
	显示表中的所有列：show all columns 表名；
	显示所有列的信息：show full columns from 表名 \G；（\G表示按列格式化显示）
	查看MySQL版本：select version();
	显示当前登录用户: select current_user();
	显示单表信息: show table status like 表名;
	显示进程数: show processlist; (该命令显示了所有连接数据库的进程数,其中包括:用户，主机，连接的数据库信息等)
	显示索引：show index from 表名；
	查看执行计划：explain 查询sql语句；（查看查询语句的执行情况，常用语SQL优化）
## MySQL中函数：
	find_in_set(str,strlist)：该函数用于判断str是否在strlist中，如果是，作为条件，返回对应数据，如果str不在strlist或strlist为空字符串，则返回值为0
		
	group_concat()：官方:该函数返回带有来自一个组的连接的非NULL值的字符串结果。
	通俗点理解：group_concat()会计算哪些行属于同一组，将属于同一组的列按照一定的拼接规则拼接好显示出来。形象的来说就是把列里的内容转化到了行里
	group_concat( [distinct] 要连接的字段 [order by 排序字段 asc/desc ] [separator '分隔符'] )
	通过使用distinct可以排除重复值，如果希望对结果中的值进行排序，可以使用oder by子句，separator是一个字符串，默认为一个逗号。
		
	concat_ws(separator,str1,str2,…): 第一个参数指定分隔符，分隔符不能为null，如果为null，返回值为null。

# MySQL引擎的区别:
   myisam与innodb的区别:
    1、InnoDB支持事物，而MyISAM不支持事物
    2、InnoDB支持行级锁，而MyISAM支持表级锁
    3、InnoDB支持MVCC, 而MyISAM不支持
    4、InnoDB支持外键，而MyISAM不支持
    5、InnoDB不支持全文索引，而MyISAM支持。
    6、InnoDB不能通过直接拷贝表文件的方法拷贝表到另外一台机器， myisam 支持
    7、InnoDB表支持多种行格式， myisam 不支持
    8、InnoDB是索引组织表， myisam 是堆表
  innodb引擎的4大特性
    1.插入缓冲（insert buffer)
    2.二次写(double write)
    3.自适应哈希索引(ahi)
    4.预读(read ahead)

## MysQL保留几位小数的4中方法
       1、round（x,d）:用于数据x的四舍五入,round(x),即round（x,0）,也就是默认d为0。其中，d可以为负数，此时表示指定小数点左边的d为整数位为0，小数位均为0。
       2、truncate（x,d）：函数返回被舍去至小数点后d位的数字x。若d为0，则结果不带有小数点或不带有小数部分；若d为负数，则截去（归零）x小数点左起第d位开始后面所有低位的值。
       3、format（x,d）：强制把数字x保留d为小数，整数部分超过三位的时候以逗号分隔，并且返回的结果是string类型的
       4、convert（num,type）：类型转换，相当于截取
          type:
            binary：二进制，铜带binary前缀的效果；
            char()：字符型，可带参数；
            date  ：日期；
            time  ：时间；
            datetime：日期时间型；
            decimal：浮点数； convert(num,decimal(10,2))
            signed：整数；
            unsigned：无符号整数；

## MySQL中String类型和日期Date类型之间的相互转化函数：
      str_to_date(date,’%Y-%m-%d %H:%i:%s’) String字符串 转 Date;
      date_format(date,’%Y-%m-%d %H:%i:%s’) Date 转 String字符串
