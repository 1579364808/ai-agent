# 第三章：配置文件与自动化配置原理

## 3.1 Spring Boot 配置文件简介
Spring Boot 默认采用application.properties或application.yml作为核心配置文件，便于统一管理参数。

### 3.1.1 常见配置项示例
```properties
server.port=8081
spring.application.name=my-springboot-app
```

---

## 3.2 配置文件类型对比
- application.properties：标准键值对，简单易读。
- application.yml：YAML格式，支持结构化数据表达。

---

## 3.3 代码演示：自定义参数读取

### application.properties
```
demo.message=Spring Boot你好！
```

### 读取演示代码
```java
package com.example.configdemo;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ConfigController {
    @Value("${demo.message}")
    private String message;

    @GetMapping("/config")
    public String display() {
        return message;
    }
}
```

---

## 3.4 Spring Boot 的自动化配置原理简介
简要描述：通过@EnableAutoConfiguration注解结合大量自动装配类（见`spring-boot-autoconfigure`包），Spring Boot能根据环境自动选择合适的配置，减少开发负担。

---

## 3.5 思考题
1. application.properties与application.yml的主要区别有哪些？
2. Spring Boot是通过什么机制实现自动化配置的？可举例说明。

---

## 3.6 总结
- 理解配置文件与自动化配置，有利于灵活调优项目行为。
- 建议结合官方文档与实操进行掌握。

## 3.7 反馈入口
- 如有不懂欢迎留言、交流。

---
