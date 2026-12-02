# Tomcat WAR 部署

WAR（Web Application Archive）是 Java Web 应用的标准打包格式，包含 Servlet、静态资源、`WEB-INF/classes`、依赖 Jar 与 `web.xml` 等。

## 构建 WAR

以 Maven 为例：

```bash
mvn clean package
ls -lh target/*.war
```

以 Gradle 为例：

```bash
./gradlew clean war
```

## 部署

目标环境通常位于 `$CATALINA_BASE/webapps/` 或 `$CATALINA_HOME/webapps/`：

```bash
sudo install -o tomcat -g tomcat -m 640 \
  app.war /opt/tomcat/webapps/app.war
sudo systemctl restart tomcat
```

Tomcat 默认会部署 `webapps` 下的 WAR。若启用了 `autoDeploy`，复制后也可能自动展开，但生产发布建议通过受控部署流程执行。

## 验证

```bash
sudo -u tomcat test -r /opt/tomcat/webapps/app.war
curl -I http://127.0.0.1:8080/app/
tail -n 200 /opt/tomcat/logs/catalina.out
```

检查：

- WAR 是否完整；
- 应用上下文路径是否正确；
- 端口是否监听；
- 日志是否出现数据库、证书、内存或类加载错误；
- JVM 与依赖版本是否兼容。

## 回滚

保留上一版本 WAR 和外部配置，发布前记录版本与校验值。失败时移除新 WAR、恢复旧 WAR 与配置，再重启服务并验证关键接口。
