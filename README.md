# 黑马程序员项目源码学习索引

本仓库整理了五个黑马程序员课程项目的**第三方公开源码镜像**，方便按项目浏览前后端结构与练习。这里是学习资料集合，**不是我的原创项目，也不是黑马程序员官方仓库**。课程与源码版本可能不同；版权及使用条件以原作者的声明为准。

## 五个项目

| 项目 | 本仓库源码 | 核心场景与技术 | 上游镜像 |
| --- | --- | --- | --- |
| 苍穹外卖 | [sources/sky-take-out](sources/sky-take-out/) | 管理端、微信小程序、菜品套餐、购物车、订单、支付；Spring Boot、MyBatis、Redis | [shuhongfan/sky-take-out](https://github.com/shuhongfan/sky-take-out) |
| 黑马点评 | [sources/hm-dianping](sources/hm-dianping/) | 商户、探店、优惠券秒杀、关注与附近商户；Spring Boot、MyBatis-Plus、Redis、Lua | [AZhangsan/heima-dianping-redis](https://github.com/AZhangsan/heima-dianping-redis) |
| 黑马头条 | [sources/heima-leadnews](sources/heima-leadnews/) | 文章、自媒体、审核、用户行为；Spring Cloud、Nacos、Kafka、MongoDB、Elasticsearch | [Money8888/heima-leadnews](https://github.com/Money8888/heima-leadnews) |
| 黑马商城 | [sources/hmall](sources/hmall/) | 单体到微服务拆分、商品、购物车、支付；Spring Cloud Alibaba、Gateway、MQ、Redis | [fangshuiyun/hmall](https://github.com/fangshuiyun/hmall) |
| 闪聚支付 | [sources/shanjupay](sources/shanjupay/) | 商户、支付订单、支付渠道与交易链路；Spring Cloud、Nacos、Seata、RocketMQ | [dong-ys/shanjupay](https://github.com/dong-ys/shanjupay) |

**官方课程入口：**[苍穹外卖 · 黑马程序员课程页](https://yun.itheima.com/course/1029.html)。其他项目请从黑马程序员官方课程页面核对课程名称和版本；上表的 GitHub 链接是第三方源码镜像，不代表官方配套源码。

## 仓库结构

```text
.
├─ docs/                  项目选型和学习规划
└─ sources/
   ├─ INDEX.md            各项目结构、模块与运行提示
   ├─ sky-take-out/       苍穹外卖（后端、管理端、小程序）
   ├─ hm-dianping/        黑马点评
   ├─ heima-leadnews/    黑马头条（仅后端）
   ├─ hmall/              黑马商城（单体版和微服务版）
   └─ shanjupay/         闪聚支付
```

更多目录和技术细节见 [源码索引](sources/INDEX.md) 与 [项目选型文档](docs/黑马项目选型与双路线.md)。

## 使用前说明

- 各项目依赖的 JDK、数据库和中间件版本不同，请分别查看对应的配置与构建文件；不要混用依赖。
- 本仓库已将发现的第三方密钥替换为占位符。运行时使用自己的凭据，不要提交真实密钥。
- 黑马头条和黑马商城在本仓库中缺少完整建表脚本；苍穹外卖的 `sky.sql` 位于 `sources/sky-take-out/`。
- 黑马商城的 `hm-service` 单体版与 `item-service`、`cart-service` 等微服务版属于同一业务的不同阶段。
- 除黑马点评上游声明 Apache-2.0 外，其余镜像未见明确的仓库许可证；请核对上游授权后再复用或分发。
