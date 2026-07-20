# manage-server

后台管理系统后端服务，使用 Java 17、Spring Boot 和 DDD 分层架构。

## 技术栈

- Java 17
- Spring Boot 4.0.7
- Maven Wrapper 3.9.16
- Spring MVC、Actuator、Bean Validation
- JUnit 5

项目暂不接入数据库、认证等业务基础设施；新增依赖应由具体业务需求驱动。

## 分层约定

代码根包为 `com.tu123dou.manage`：

```text
application/       应用服务、命令与查询编排
domain/            聚合、实体、值对象、领域服务与仓储接口
infrastructure/    配置和领域接口的技术实现
interfaces/        HTTP 等入站适配器
```

依赖方向应始终指向领域层：`interfaces -> application -> domain`，
`infrastructure` 负责实现领域层声明的端口。领域层不得依赖 Spring 或具体存储技术。

## 本地开发

仅需安装 JDK 17，Maven 由 Wrapper 自动下载：

```bash
./mvnw spring-boot:run
```

默认监听 `http://localhost:8080`，所有 HTTP 地址均带 `/api` 前缀。

### 环境变量

| 变量 | 默认值 | 用途 |
| --- | --- | --- |
| `APP_PORT` | `8080` | HTTP 端口 |
| `APP_CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | 允许跨域的前端源，多个值用逗号分隔 |
| `SPRING_PROFILES_ACTIVE` | 空 | Spring Profile，例如 `local` |

不要提交本地 `.env` 或任何密钥。

## 健康检查

```bash
curl http://localhost:8080/api/actuator/health
```

正常响应：

```json
{"status":"UP"}
```

Actuator 目前仅公开 `health`，不会暴露环境变量或其他内部信息。

## 构建与检查

```bash
./mvnw test       # 运行测试
./mvnw verify     # 编译、测试并执行完整 Maven 校验生命周期
./mvnw package    # 生成 target/manage-server-0.0.1-SNAPSHOT.jar
```

运行构建产物：

```bash
java -jar target/manage-server-0.0.1-SNAPSHOT.jar
```

## 前端联调约定

前端本地环境的 API 基础地址应配置为：

```dotenv
VITE_API_BASE_URL=http://localhost:8080/api
```

健康检查完整地址为 `GET ${VITE_API_BASE_URL}/actuator/health`。若前端开发服务器
不是 `http://localhost:5173`，启动后端前需通过 `APP_CORS_ALLOWED_ORIGINS` 配置其
Origin（仅包含协议、主机和端口，不含路径）。
