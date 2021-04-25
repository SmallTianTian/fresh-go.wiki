### 工程目录结构

使用如下命令创建一个完整的项目

```shell
fresh-go new helloword \ # 创建项目最简单的方式
                --grpc \ # （可选）该项目需要 gRPC
                --http \ # （可选）该项目需要 HTTP
                --proxy  # （可选）该项目需要 gRPC 代理
```



你将得到这样的目录结构

```
.
├── api         // 这里存放 proto、OpenAPI/swagger、JSON schema 等文件，不应该有处理逻辑。
|    └── demo
|          └── v1
|               ├── demo.proto
|               ├── demo.pb.go
|               ├── demo.pb.gw.go
|               └── demo.swagger.json
|
├── cmd         // 这里存放着本项目的应用，每个应用一个文件夹
|    └── helloword    // 这是一个叫 helloword 的应用
|            └── main.go    // 应用启动文件
|
├── configs     // 这里存放着配置文件模板或默认配置
|      └── dev_config.yaml
|
├── deployments // IaaS、PaaS、系统和容器编排部署配置和模板
├── docs        // 设计和用户文档
├── ent         // 这里存放着 ent orm 框架相关代码
├── githooks    // git hooks
├── internal    // 这里的代码不会被其他项目所依赖，放业务代码比较合适
|      ├── conf     // 配置相关的代码
|      ├── models   // 如果 ent/schema 中的 struct 无法满足使用，在这里额外定义
|      ├── repo     // 持久化相关代码，db/redis
|      ├── service  // 业务逻辑地址
|      └── server   // 服务实例启动/停止
|
├── pkg         // 一些公共的代码，比如日志、中间件等
├── scripts     // 放一些脚本文件
├── test        // 放测试文件的地方
├── go.mod
├── go.sum
└── Makefile
```