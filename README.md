# xyClub

在线访问：[https://182.92.176.188/](https://182.92.176.188/)

xyClub 是一个面向程序员的面试刷题平台。本仓库提供后端服务，覆盖微信验证码登录、题目分类与标签、题目检索、专项练习与练习报告。

前端独立维护。[xyclub-front](https://github.com/lxygwr521/xyclub-front)

## 技术栈

Java · Spring Boot · Spring Cloud Alibaba · Spring Cloud Gateway · Nacos · MyBatis · MySQL · Redis · Sa-Token · Elasticsearch

## 服务模块

| 模块 | 默认端口 | 职责 |
| --- | ---: | --- |
| `xyclub-gateway` | 5000 | API 路由与统一鉴权 |
| `xyclub-auth` | 3011 | 登录、用户与权限管理 |
| `xyclub-subject` | 3000 | 题库、分类标签与题目检索 |
| `xyclub-practice` | 3013 | 组卷、答题、交卷与练习报告 |
| `xyclub-wx` | 3012 | 微信公众号回调与登录验证码 |
| `xyclub-oss` | 4000 | 文件上传与对象存储 |

## 本地启动

1. 安装 JDK 和 Maven，准备 MySQL、Redis 和 Nacos。参考各模块的 `application.yml` 和 `bootstrap.yml` 配置连接参数、初始化业务数据库，使用题目全文搜索时配置 Elasticsearch。
2. 如需同时启动前端，安装 Node.js 和 pnpm，在后端目录的上一级执行 `git clone https://github.com/lxygwr521/xyclub-front.git xy-club-front`。
3. 在后端仓库根目录执行以下 Windows PowerShell 命令，将示例路径替换成你的 Natapp 启动脚本路径。

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\start-all.ps1 -NatappScriptPath 'C:\path\to\run_natapp.bat'
   ```

脚本默认构建并启动认证、题目、练习、微信和网关服务。仅启动后端时加 `-SkipFrontend`，复用已构建的 JAR 时加 `-SkipBuild`。需要文件上传时，在 `xyclub-oss` 模块中单独配置并启动 OSS 服务。

启动后，前端地址为 `http://localhost:5173`，网关地址为 `http://localhost:5000`，日志位于 `.run/`。执行 `powershell -ExecutionPolicy Bypass -File .\scripts\stop-all.ps1` 停止脚本启动的进程。

## 许可证

[Apache License 2.0](LICENSE)
