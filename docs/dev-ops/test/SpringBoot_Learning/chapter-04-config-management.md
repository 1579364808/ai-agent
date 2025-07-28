# 第4章 配置管理与Profile多环境切换

## 目录
1. 配置文件介绍
2. 多环境Profile原理
3. 应用场景举例
4. 代码示例与实践
5. 常见问题与优化
6. 反馈与改进

---

## 核心知识点
- application.properties 和 application.yml 区别
- Spring Boot Profile机制
- 环境隔离与参数注入

---

## 代码区块
```java
// application.yml 示例
server:
  port: 8080
spring:
  profiles:
    active: dev
---
// application-dev.yml 示例
app:
  name: dev-demo
```

---

## 运行说明
1. 切换 profile: 修改 `spring.profiles.active` 即可。
2. 运行 `SpringBootApplication` 主类，观察不同配置文件的加载与生效。

---

## 反馈渠道
- 邮箱: support@example.com
- GitHub: https://github.com/KnowledgePlanet/ai-agent-station-study-app/issues

请将问题、建议和需求通过上述渠道反馈，我们将在1-2个工作日予以回复。所有反馈会定期归档和记录，用于内容持续优化与透明追踪。
