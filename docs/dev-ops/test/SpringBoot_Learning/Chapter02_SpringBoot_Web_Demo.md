# 第二章：第一个Spring Boot Web项目实战

## 2.1 章节目标
- 通过实际步骤，带领读者开发一个可访问的Spring Boot Web项目。
- 深入理解Spring Boot下Web开发的基础流程。

## 2.2 创建Web工程
### 2.2.1 添加Web依赖
可以通过Spring Initializr勾选Spring Web starter，或在`pom.xml`加入：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

### 2.2.2 Controller编写
创建控制器响应浏览器请求：

```java
package com.example.webdemo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {
    @GetMapping("/hello")
    public String sayHello() {
        return "Hello, Web!";
    }
}
```

## 2.3 访问和测试
- 启动应用，访问 `http://localhost:8080/hello`，应返回 `Hello, Web!`。
- 可配合Postman等工具进行接口调试。

## 2.4 思考题
1. Spring Boot中如何实现一个RESTful接口？
2. 除了GET，还能用哪些注解声明其他HTTP方法？

## 2.5 总结
- 实践是最佳老师，建议亲手完成代码实验。
- 理解Starter依赖作用，养成模块化开发思维。

## 2.6 反馈入口
- 有问题可通过学习平台、群组交流反馈。

---
文档持续完善中，欢迎你的反馈建议！
