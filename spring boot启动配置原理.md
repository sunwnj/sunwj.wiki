# spring boot启动配置原理

**几个重要的回调事件**

1. 配置在MEAT/INF/spring.factories

   **ApplicationContextInitializer**

   **SpringApplicationRunListener**

2. 只需要放在IOC容器中

   **ApplicationRunner**

   **CommandLineRunner**

   ​

## 启动流程

### 1. 创建SpringApplication对象

```java
public SpringApplication(ResourceLoader resourceLoader, Class<?>... primarySources) {
        this.sources = new LinkedHashSet();
        this.bannerMode = Mode.CONSOLE;
        this.logStartupInfo = true;
        this.addCommandLineProperties = true;
        this.addConversionService = true;
        this.headless = true;
        this.registerShutdownHook = true;
        this.additionalProfiles = new HashSet();
        this.isCustomEnvironment = false;
        this.lazyInitialization = false;
        this.resourceLoader = resourceLoader;
  // 主配置类参数不能为空
        Assert.notNull(primarySources, "PrimarySources must not be null");
  // 保存主配置类
        this.primarySources = new LinkedHashSet(Arrays.asList(primarySources));
  // 判断当前是否是一个web应用
        this.webApplicationType = WebApplicationType.deduceFromClasspath();
  /**
  /*从类路径下找到META-INF/spring.factories配置的所有ApplicationContextInitializer；然后保存起来。
  /*Enumeration<URL> urls = classLoader != null ? classLoader.getResources("META-     /*INF/spring.factories") : ClassLoader.getSystemResources("META-INF/spring.factories");
  */
  this.setInitializers(this.getSpringFactoriesInstances(ApplicationContextInitializer.class));
  // 从类路径下找到ETA-INF/spring.factories配置的所有ApplicationListener
        this.setListeners(this.getSpringFactoriesInstances(ApplicationListener.class));
  // 从多个配置类中找到又main方法的主配置类
        this.mainApplicationClass = this.deduceMainApplicationClass();
    }
```

### 2. 运行run方法

```java
public ConfigurableApplicationContext run(String... args) {
   StopWatch stopWatch = new StopWatch();
   stopWatch.start();
   ConfigurableApplicationContext context = null;
   FailureAnalyzers analyzers = null;
   configureHeadlessProperty();
    
   //获取SpringApplicationRunListeners；从类路径下META-INF/spring.factories
   SpringApplicationRunListeners listeners = getRunListeners(args);
    //回调所有的获取SpringApplicationRunListener.starting()方法
   listeners.starting();
   try {
       //封装命令行参数
      ApplicationArguments applicationArguments = new DefaultApplicationArguments(
            args);
      //准备环境
      ConfigurableEnvironment environment = prepareEnvironment(listeners,
            applicationArguments);
       		//创建环境完成后回调SpringApplicationRunListener.environmentPrepared()；表示环境准备完成
       
      Banner printedBanner = printBanner(environment);
       
       //创建ApplicationContext；决定创建web的ioc还是普通的ioc
      context = createApplicationContext();
       
      analyzers = new FailureAnalyzers(context);
       //准备上下文环境;将environment保存到ioc中；而且applyInitializers()；
       //applyInitializers()：回调之前保存的所有的ApplicationContextInitializer的initialize方法
       //回调所有的SpringApplicationRunListener的contextPrepared()；
       //
      prepareContext(context, environment, listeners, applicationArguments,
            printedBanner);
       //prepareContext运行完成以后回调所有的SpringApplicationRunListener的contextLoaded（）；
       
       //s刷新容器；ioc容器初始化（如果是web应用还会创建嵌入式的Tomcat）；Spring注解版
       //扫描，创建，加载所有组件的地方；（配置类，组件，自动配置）
      refreshContext(context);
       //从ioc容器中获取所有的ApplicationRunner和CommandLineRunner进行回调
       //ApplicationRunner先回调，CommandLineRunner再回调
      afterRefresh(context, applicationArguments);
       //所有的SpringApplicationRunListener回调finished方法
      listeners.finished(context, null);
      stopWatch.stop();
      if (this.logStartupInfo) {
         new StartupInfoLogger(this.mainApplicationClass)
               .logStarted(getApplicationLog(), stopWatch);
      }
       //整个SpringBoot应用启动完成以后返回启动的ioc容器；
      return context;
   }
   catch (Throwable ex) {
      handleRunFailure(context, listeners, analyzers, ex);
      throw new IllegalStateException(ex);
   }
}
```

### 3. 事件监听机制

#### 配置在META-INF/spring.factories

**ApplicationContextInitializer**

```java
// 测试自定义 ApplicationContextInitializer
public class HelloApplicationContextInitializer implements ApplicationContextInitializer<ConfigurableApplicationContext> {
    @Override
    public void initialize(ConfigurableApplicationContext applicationContext) {
        System.out.println("ApplicationContextInitializer...initialize..."+applicationContext);
    }
}

```

**SpringApplicationRunListener**

```java
public class HelloSpringApplicationRunListener implements SpringApplicationRunListener {

  // 这个有参构造必须有，否则回抛出错误 - NoSuchMethodException
 /** Caused by: java.lang.NoSuchMethodException: 	  com.sunwj.webstart.listener.HelloSpringApplicationRunListener.<init>(org.springframework.boot.SpringApplication, [Ljava.lang.String;)
	at java.lang.Class.getConstructor0(Class.java:3082)
	at java.lang.Class.getDeclaredConstructor(Class.java:2178)
	at org.springframework.boot.SpringApplication.createSpringFactoriesInstances(SpringApplication.java:440)
	... 6 more
	*/
  
    public HelloSpringApplicationRunListener(SpringApplication application, String[] args){}



    @Override
    public void starting() {
        System.out.println("========SpringApplicationRunListener========starting=======");
    }

    @Override
    public void environmentPrepared(ConfigurableEnvironment environment) {
        System.out.println("========SpringApplicationRunListener========environmentPrepared=======");
    }

    @Override
    public void contextPrepared(ConfigurableApplicationContext context) {
        System.out.println("========SpringApplicationRunListener========contextPrepared=======");
    }

    @Override
    public void contextLoaded(ConfigurableApplicationContext context) {
        System.out.println("========SpringApplicationRunListener========contextLoaded=======");
    }

    @Override
    public void started(ConfigurableApplicationContext context) {
        System.out.println("========SpringApplicationRunListener========started=======");
    }

    @Override
    public void running(ConfigurableApplicationContext context) {
        System.out.println("========SpringApplicationRunListener========running=======");
    }

    @Override
    public void failed(ConfigurableApplicationContext context, Throwable exception) {
        System.out.println("========SpringApplicationRunListener========failed=======");
    }
}
```

**配置文件 META-INF/spring.factories**

```properties
org.springframework.context.ApplicationContextInitializer=\
com.sunwj.webstart.listener.HelloApplicationContextInitializer

org.springframework.boot.SpringApplicationRunListener=\
com.sunwj.webstart.listener.HelloSpringApplicationRunListener 
```

#### 不需要配置文件，只需要放在IOC容器中

**ApplicationRunner**

```java
@Component
public class HelloApplicationRunner implements ApplicationRunner {
    @Override
    public void run(ApplicationArguments args) throws Exception {
        System.out.println("========ApplicationRunner========run=======");
    }
}
```

**CommandLineRunner**

```java
@Component
public class HelloCommandLineRunner implements CommandLineRunner {
    @Override
    public void run(String... args) throws Exception {
        System.out.println("========CommandLineRunner========run======="+ Arrays.asList(args));
    }
}
```

