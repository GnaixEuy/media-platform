<div align="center">

# 媒体平台 · 后端 v1

仿抖音短视频平台的微服务后端，提供登录、视频流、点赞、评论、关注和文件上传。

![Java](https://img.shields.io/badge/Java-11-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.3.12-6DB33F?logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Hoxton.SR12-6DB33F?logo=spring&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

</div>

> [!NOTE]
> 这是 2022 至 2023 年的个人学习项目，已停止开发，部分功能没有做完，不要直接用于生产环境。
>
> 后来重构出了 [media-platform-v2](https://github.com/GnaixEuy/media-platform-v2)，但[现有客户端](https://github.com/GnaixEuy/media-user-client)对接的仍是这个版本。

## 相关仓库

| 仓库 | 说明 |
| --- | --- |
| **media-platform**（本仓库） | 后端 v1：Spring Cloud 微服务，配套现有客户端 |
| [media-platform-v2](https://github.com/GnaixEuy/media-platform-v2) | 后端 v2：重构版，配套管理端 |
| [media-admin](https://github.com/GnaixEuy/media-admin) | 管理端：Vue 2 + Element UI |
| [media-user-client](https://github.com/GnaixEuy/media-user-client) | 客户端：Flutter，对接后端 v1 |

## 服务

| 模块 | 端口 | 网关路径 | 内容 |
| --- | --- | --- | --- |
| `media-gateway` | 16666 | — | 统一入口，校验令牌并把用户信息传给下游 |
| `media-uaa` | 8500 | `/api/uaa/**` | 手机号注册，用 OAuth2 密码模式登录 |
| `media-user` | 8081 | `/api/user/**` | 用户资料、关注，用户的封禁和删除 |
| `media-file` | 8082 | `/api/file/**` | 生成腾讯云 COS 上传地址，记录文件信息 |
| `media-feed` | 8083 | `/api/feed/**` | 发布视频、热门、关注和个人作品列表，视频管理 |
| `media-like` | 8087 | `/api/like/**` | 点赞、取消点赞、点赞数和点赞用户 |
| `media-comment` | 8088 | `/api/comment/**` | 评论、评论点赞、删除评论 |
| `media-common` | — | — | 公共实体、异常、Feign 配置和工具类 |

除 `/api/uaa/**` 外，请求都要带上 `Authorization: Bearer <token>`。

## 技术栈

- Spring Boot 2.3.12、Spring Cloud Hoxton.SR12、Spring Cloud Alibaba 2.2.8
- Spring Cloud Gateway、OpenFeign、Nacos（注册中心和配置中心）
- Spring Security OAuth2、JWT
- Spring Data JPA、MySQL、Redis
- MapStruct、Lombok、腾讯云 COS

## 运行项目

**环境要求**：JDK 11、Maven、MySQL、Redis、Nacos。

仓库里没有 Nacos 配置，建表脚本也在后续提交中删除了，需要按下面的步骤补上。

1. 克隆并编译

   ```bash
   git clone https://github.com/GnaixEuy/media-platform.git && cd media-platform
   ```

   ```bash
   mvn clean package -DskipTests
   ```

2. 创建数据库。名称必须是 `media`，代码里写死了这个名字

   ```sql
   CREATE DATABASE media DEFAULT CHARACTER SET utf8mb4;
   ```

3. 启动 Nacos（`127.0.0.1:8848`），在 `DEFAULT_GROUP` 下新建三份 YAML 配置

   `datasource.yml`：

   ```yaml
   spring:
     datasource:
       url: jdbc:mysql://127.0.0.1:3306/media?serverTimezone=Asia/Shanghai&characterEncoding=UTF-8&useSSL=false&allowPublicKeyRetrieval=true
       username: root
       password: 你的密码
     jpa:
       hibernate:
         ddl-auto: update
     main:
       allow-bean-definition-overriding: true
   ```

   `other-config.yml`：

   ```yaml
   spring:
     redis:
       host: 127.0.0.1
       port: 6379
   ```

   `tencent.yml`：

   ```yaml
   cos:
     bucket: 存储桶名称
     region: 地域
     secret-id: 你的 SecretId
     secret-key: 你的 SecretKey
   ```

4. 在 IDE 中依次启动 `media-user`、`media-feed`、`media-like`、`media-comment`，表会自动创建

5. 执行初始化脚本，补上软删除字段、角色和 OAuth 客户端

   <details>
   <summary>展开 SQL</summary>

   ```sql
   ALTER TABLE feed ADD COLUMN is_del INT NOT NULL DEFAULT 0;

   INSERT INTO role (id, name, title, created_date_time, updated_date_time)
   VALUES ('1', 'ROLE_USER', '普通用户', NOW(), NOW()),
          ('2', 'ROLE_ADMIN', '管理员', NOW(), NOW());

   CREATE TABLE oauth_client_details (
     client_id               VARCHAR(255) NOT NULL PRIMARY KEY,
     resource_ids            VARCHAR(255),
     client_secret           VARCHAR(255),
     scope                   VARCHAR(255),
     authorized_grant_types  VARCHAR(255),
     web_server_redirect_uri VARCHAR(255),
     authorities             VARCHAR(255),
     access_token_validity   INT,
     refresh_token_validity  INT,
     additional_information  TEXT,
     autoapprove             VARCHAR(255)
   );

   -- 客户端 c1，密钥为 secret
   INSERT INTO oauth_client_details
   VALUES ('c1', 'res1', '$2a$10$UmGvnYkVcMwvv.Tki2hd2.1TwSbB3FmQuJDduq0cnIVoCYkvAh5Ey',
           'ROLE_ADMIN,ROLE_USER,ROLE_API', 'password,refresh_token',
           NULL, NULL, 259200, 31536000, NULL, 'false');
   ```

   </details>

6. 启动 `media-uaa`、`media-file` 和 `media-gateway`

注册和登录示例：

```bash
curl http://localhost:16666/api/uaa/auth/register -H 'Content-Type: application/json' -d '{"phone":"13800000001","password":"demo123","verificationCode":"0"}'
```

```bash
curl http://localhost:16666/api/uaa/oauth/token -d 'client_id=c1&client_secret=secret&grant_type=password&username=13800000001&password=demo123'
```

以上流程已在 JDK 11 下验证，验证时用启动参数代替了 Nacos。文件上传需要真实的 COS 密钥，没有验证。

## 已知问题

- 注册时不校验验证码，也不检查手机号是否已注册。同一个手机号注册两次后，这个号码就无法登录
- 视频管理、用户列表、封禁和删除等管理接口没有校验管理员角色，普通用户登录后也能调用
- JWT 签名密钥写死在代码里，部署前必须更换
- 视频地址的 COS 域名写死在 `FeedServiceImpl` 中，换成自己的存储桶时要一起修改
- 热门列表没有分页，每次返回全部视频
