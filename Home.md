**Spring源码分析学习过程，结合spring-demo作为程序入口，对源码进行debug并添加注释。**

## 环境准备
github上下载源码到本地。如何编译，网上很多，可以参考这篇文章：[Spring原理分析1---Spring源码环境搭建和Demo](https://blog.csdn.net/fyzLucky2015/article/details/77943955)

**创建demo项目spring-demo**

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	   xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">
	<bean id="helloSpring" class="me.alanzhang.HelloSpringImpl"/>
</beans>
```
**调试程序**
```
public class App 
{
    public static void main( String[] args )
    {
		String XMLPath = "/spring-demo/src/resources/bean.xml";
		ApplicationContext applicationContext = new FileSystemXmlApplicationContext(XMLPath);
		HelloSpring helloSpring = (HelloSpring) applicationContext.getBean("helloSpring");
		System.out.println(helloSpring.sayHello("alan"));
    }
}
```
**编译遇到的问题**
![error](https://github.com/alanzhang211/learning-note/raw/master/img/spring/ioc-error.png)

解决：spring-demo的pom.xml增加commons-logging即可。





