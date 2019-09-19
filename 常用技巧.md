# 1. 对文本内容进行gbk编码：
	native2ascii -encoding GBK
# 2. 唯一索引和联合索引的区别：
    唯一索引是指创建一个字段为索引，你在sql执行语句中带着这个字段作为查询条件的时候，数据库的内核引擎会根据散列排序算法去快速查找这条具体的信息；联合索引是把多个字段组合起来作为一个索引，这个联合索引的用途是 在你创建联合索引的时候，联合索引字段中，你把第一个字段带进来作为查询条件的话，联合索引是起作用的，如果你排除当初创建联合索引中的第一个字段，带其他字段的话，这个联合索引是失效的；打个比方，我现在是relation_id/tide_id/is_org创建了联合索引，如果我的SQL条件中带入了relation_id,其他字段带入也好，不带入也好，联合索引是有作用的，如果你不带relation_id,无论你用其他什么组合字段带入，这个联合索引是不会启用的
	
# springboot 项目管理：
	controller层注解： @RestController = @Controller + @ResponseBody
	        @ResponseBody注解，该类下的所有方法都会返回json数据格式
	    方法注解：
		@RequestMapping(value="接口路径",method="RequestMethod.GET/POST/DELETE/PUT",produces="application/json;charset=utf-8")
		    method：该请求使用哪种请求方式
		    produces：请求的参数设置和响应给前台数据的编码设置
	service层注解：@Service 
	   方法注解：
		事务注解 @Transactional(roolbackFor={Exception.class}) 
			
	application层注解：
		@SpringBootApplication（scanBasePackages=“”） //包扫描
		@MapperScan（value=“”） //mapper文件扫描
		@EnableTransactionManagement  //允许事务管理
			
# @Transactional
	一、特性
		1、service类标签(一般不建议在接口上)上添加@Transactional，可以将整个类纳入spring事务管理，在每个业务方法执行时都会开启一个事务，不过这些事务采用相同的管理方式。
		2、@Transactional 注解只能应用到 public 可见度的方法上。 如果应用在protected、private或者 package可见度的方法上，也不会报错，不过事务设置不会起作用。
		3、默认情况下，Spring会对unchecked异常进行事务回滚；如果是checked异常则不回滚。 
		什么是checked异常，什么是unchecked异常？
			java里面将派生于Error或者RuntimeException（比如空指针，1/0）的异常称为unchecked异常，其他继承自java.lang.Exception得异常统称为Checked Exception，如IOException、TimeoutException等
		4、只读事务
			@Transactional(paganation=Propagation.NOT_SUPPORTED,readOnly=true)
			只读事务之爱子事务启动时应用，否则即使配置也不会被忽略
			启动事务会增加线程开销，数据库因共享读取而锁定（具体跟数据库属性和事务隔离级别有关）。通常情况下，仅是读取数据时，不必设置只读事务而增加额外的系统开销。
	二、事务传播模式
		1、REQUIRED(默认模式)：业务方法需要在一个容器里运行，如果方法运行时，已经处在一个事务中，那么假如到这个事务，否则自己新建一个新的事务。
		2、NOT_SUPPORTED：声明方法不需要事务，如果方法没有关联到一个事务，容器不会为他开启事务，如果方法在一个事务中被调用，该事务会被挂起，调用结束后，原先的事务会恢复执行。
		3、REQUIRES NEW：不管是否存在事务，该方法总会为在即发起一个新的事务。如果方法已经运行在一个是事务中，则原有事务挂起，新的事务被创建。
		4、MANDATORY：该方法只能在一个已存在的事务中执行。业务方法不能发起自己的事务。如果在没有事务的环境下被调用，容器抛出例外。
		5、SUPPORTED：该方法在某个事务范围内被调用，则方法成为该事务的一部分。如果方法在该事务范围外被调用，该方法就在没有事务的环境下执行。
		6、NEVER：该方法绝对不能在事务范围内执行。如果在就抛例外。只有该方法没有关联到任何事务，才正常执行。
		7、NESTED：如果一个活动的事务存在，则运行在一个嵌套的事务中。如果没有活动事务，则按Required属性执行，她使用了一个单独的事务，这个事务拥有多个可以回滚的保存点，内部事务的回滚不会对外部事务造成影响。它只对DataSourceTransactionManager事务管理器起效。
	三、解决Transactional注解事务不回滚
		1、检查你的方法是不是public 的
		2、异常类型是不是unchecked异常
			1、让checked例外也回滚： @Transactional(rollbackFor=Exception.class)，一般只需添加这个即可
			2、让unchecked例外不回滚： @Transactional(notRollbackFor=RunTimeException.class)
			3、不需要事务管理的(只查询的)方法：@Transactional(propagation=Propagation.NOT_SUPPORTED)，或者不添加
		3、数据库引擎要支持事务，如果是MySQL，注意表要使用支持事务的引擎，比如innerDB；如果是myisam，事务是不起作用的
		4、是否开启了对注解的解析
			<tx:annotation-driven transaction-manager="transactionManager" proxy-target-class="true" />
		5、spring是否扫描到你这包，如下是扫描到org.test的包
			<context:component-scan base-package="org.test"></context:component-scan>
		6、如果针对出现的异常已经使用了try-catch ，spring会认为已经处理来了异常，那么需要在catch 中将异常抛出或者手动回滚
			解决方法一、抛出异常
				throw new Exception("抛出异常");
			解决方法二、代码控制事务回滚
				TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
				
				
# SpringBoot管理下的项目
    RestTemplate之调用别人的接口：exchange()
		public <T> ResponseEntity<T> exchange(String url, HttpMethod method, @Nullable HttpEntity<?> requestEntity, Class<T> responseType) 
		url:请求地址，如果需要在url中带参数，使用String.format()，用%s拼接即可;
		method:请求方式，HttpMethod是一个枚举类型，有GET、POST、DELETE等方法;
		requestEntity:请求参数，这个主要是POST等有请求体的方法才需要，GET、DELETE等方法可以为null;
		responseType:返回数据类型
			
		
# Date日期取年份:
    public static void main(String[] args) {
        Date d = new Date();
        Calendar c = Calendar.getInstance();
        c.setTime(d);
        int year = c.get(Calendar.YEAR);
        System.out.println(year);
    }
	
    public static void main(String[] args){
        Date date = new Date();
        LocalDate localDate = date.toInstant().atZone(ZoneId.systemDefault()).toLocalDate();
        int year  = localDate.getYear();
        int month = localDate.getMonthValue();
        int day   = localDate.getDayOfMonth();
    }
# String类型时间戳转UTC时间（yyyy-MM-dd'T'HH:mm:ss.sss'Z'）
    public static void main(String[] args){
        1.先将String类型的长时间戳转换为long类型
        Long time=Long.valueOf(startTime);
        Instant instant=Instant.ofEpochMilli(time);
        LocalDateTime localDateTime=LocalDateTime.ofInstant(instant,ZoneId.systemDefault());
        2.localDateTime适用于针对时间的加减法操作,直接操作到年月日
        localDateTime = localDateTime.plusDays();
        localDateTime = localDateTime.plusMonths();
        localDateTime = localDateTime.plusYears();
        3.将localDateTime转换为zonedDateTime可直接转换为UTC时间
        ZonedDateTime zonedDateTime=localDateTime.atZone(ZoneId.systemDefault()).withZoneSameInstant(ZoneOffset.UTC);
        String utcStr=zonedDateTime.toString();
    }
	
	
	
		

	
	

