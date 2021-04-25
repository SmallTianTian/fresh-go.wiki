### 前言

> ​	新建一个项目，我们需要很多非业务代码相关的文件，它们可能来自其他项目，也可能来自自己的想法，但要正常运行起来，往往需要花费我们很多时间，对提高工作效率毫无帮助。

fresh-go 是一个快速项目生成器，在设计上，它遵循如下准则：

- 简单。生成完项目即可运行，快速查看效果。
- 高效。通过简单的命令即可完成诸如 gRPC proto 创建等需求。
- 通用。基础库不自建，使用 [gin](https://github.com/gin-gonic/gin)、[ent](https://github.com/ent/ent)、[viper](https://github.com/spf13/viper)、[gRPC](https://github.com/grpc/grpc-go) 等知名框架，没有换框架的负担。



fresh-go 不仅仅只是一个快速项目生成器，它也将引入 git commit 规范、热调试等工具，立志成为你开发路上的良师益友。