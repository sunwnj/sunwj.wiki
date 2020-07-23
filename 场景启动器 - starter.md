# 场景启动器 - starter

### 自定义 - starter

starter ： 

 1.  这个场景需要用到的依赖是什么？

 2.  如何编写自动配置？

     ```java
     @Configuration // 指定这是一个配置类
     @ConditionalOnXXX //在指定条件成立的情况下自动配置类生效
     @AutoConfigureOrder // 指定自动配置类的顺序
     @AutoConfigureAfter // 指定自动配置类的顺序，在哪些类之后

     @Bean // 给容器中添加组件

     @ConfigurationProperties // 结合相关xxxProperties类来绑定相关的配置
     @EnableConfigurationProperties // 让xxxProperties生效加入到容器中
     ```

     ```properties
     # 自动配置类要能加载
     # 将需要启动就加载的自动配置类，配置在META-INF/spring.factories
     org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
     org.springframework.boot.autoconfigure.admin.SpringApplicationAdminJmxAutoConfiguration,\
     org.springframework.boot.autoconfigure.aop.AopAutoConfiguration,\
     ```

	3. ​