# 第一章：Spring Boot 简介与环境搭建

## 1.1 课程介绍
本章将带你了解Spring Boot的基础知识，并实操完成开发环境的安装与配置。通过本章内容，你将能够理解Spring Boot的优势、核心概念以及为后续开发做好准备。

## 1.2 Spring Boot 简介

### 什么是Spring Boot？
Spring Boot 是由 Pivotal 团队提供的一个全新框架，其设计目标是用来简化Spring应用的初始搭建以及开发过程。它通过约定大于配置、开箱即用的理念，极大地提升了开发效率，降低了项目上手难度。

#### 核心特性：
- 自动配置
- 内嵌服务器（Tomcat、Jetty）
- 无需繁杂XML配置
- 丰富的Starter依赖，便捷集成各种组件

----

## 1.3 开发环境搭建

### 1.3.1 JDK 安装
- 推荐使用 JDK 8 或更高版本。
- 可在 [Oracle 官网](https://www.oracle.com/java/technologies/downloads/) 或 [OpenJDK 官网](https://jdk.java.net/) 下载。

### 1.3.2 Maven 安装与配置
- 推荐使用 Maven 3.3 及以上版本。
- 配置好 `MAVEN_HOME` 和 `PATH` 环境变量。

### 1.3.3 IDE 推荐
- IntelliJ IDEA（极力推荐）
- Eclipse 也可作为备选

----

## 1.4 创建第一个 Spring Boot 项目

### 1.4.1 使用 Spring Initializr 生成项目

#### 操作流程：
1. 访问 [Spring Initializr](https://start.spring.io/) 网站。
2. 填写项目信息（Group、Artifact等），选择依赖如Spring Web。
3. 点击“Generate”，下载生成的项目。
4. 在IDE中导入该项目。

### 1.4.2 代码示例

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }

    @GetMapping("/")
    public String home() {
        return "Hello, Spring Boot!";
    }
}
```

### 1.4.3 运行说明
- 在IDE中运行DemoApplication的main方法。
- 浏览器访问 `http://localhost:8080/`，应看到 `Hello, Spring Boot!`。

----

## 1.5 思考题
1. Spring Boot 相较于传统 Spring 带来了哪些主要优势？
2. Spring Boot 的自动配置机制大致是如何工作的？
3. 请简述用Spring Initializr快速创建项目的流程。

----

## 1.6 本章要点总结
- Spring Boot 专注于“约定大于配置”，简化Java后端开发。
- 环境搭建步骤需有条不紊，确保JDK、Maven、IDE配置正确。
- 建议亲自实践，做到“边学边用”。

---

## 1.7 反馈与交流入口
- 如有疑问或建议，欢迎加入学习交流群或在文档留言区反馈。

> 文档持续优化中，欢迎你的宝贵反馈！
