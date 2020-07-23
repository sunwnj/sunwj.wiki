## 配置忽略列表

**1. 准备配置文件**

编写global.gitignore文件，内容为：

*.classpath

target/

.classpath

.settings/

*.log

*.class

bin/

.gitignore

.project

*.gitignore

.inf

*.inf

.idea/

*.iml

*.prefs

*.properties



**2. 执行命令脚本**

git config --global core.excludesfile '/e/work/global.gitignore'

**PS: 注意把路径替换为自己的**



