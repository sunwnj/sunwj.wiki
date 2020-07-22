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

### 运行run方法

```java

```

