更新：5/31/2016 | 个人邮箱：<mailto:penglong95.li@gmail.com>

## 安装使用

具体使用请见： [PBlog-releases](https://github.com/penglongli/PBlog/releases/)

**Note:**
其中的release并不一定是最新的war包，如果想要获得最新的war包请clone源代码，然后在命令行执行：
``` java
mvn package -DskipTests
```
即可在target中生成PBlow.war文件

## 源码阅读调试
源码阅读在下边会以首页举例，其他内容与其类似。

**Note:**
在这个博客中，移动端与PC端是写了两套页面，在PC端使用了Angular，移动端并没有使用Angular。

### 环境要求
* JDK: 1.7+
* MySql: 5.5+
* Tomcat 7+

### 首页(PC端)功能讲解
![](http://www.pelinli.com/static/image/9cfc537ce8ce41be94c05f15979f7ea3.png)
### 首页(移动端)功能讲解


