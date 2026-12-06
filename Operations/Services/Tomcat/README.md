# Tomcat

Tomcat 是 Java Servlet、JSP 和 WebSocket 容器，常用于部署 WAR 或作为 Spring Boot 的外部容器。

## 文档

| 文档 | 内容 |
| --- | --- |
| [WAR 部署](WarDeployment.md) | WAR 结构、部署目录和启动检查 |

## 基础检查

```bash
java -version
catalina.sh version
tail -f "$CATALINA_BASE/logs/catalina.out"
ss -lntp | grep -E '8080|8005|8009'
```

应用启动失败时先查看 `catalina.out`、`localhost.log` 和 `catalina.<date>.log`，再检查 JDK 版本、应用配置、端口冲突和文件权限。
