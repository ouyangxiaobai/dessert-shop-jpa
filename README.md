# 甜品选购与订单管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/52113) · [GitHub](https://github.com/ouyangxiaobai/dessert-shop-jpa) · [Gitee](https://gitee.com/asdfasdasdfe/dessert-shop-jpa)

顾客可以浏览甜品、加入收藏、管理地址和查看订单。商品与订单流程分别关联首页、IndentController 和 EvaluateController。公开版将支付与短信参数留给本地环境配置。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 甜品站登录

![甜品站登录](docs/1.png)

### 甜品详情

![甜品详情](docs/2.png)

### 商品信息

![商品信息](docs/3.png)

### 运营后台

![运营后台](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 11 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE dessert CHARACTER SET utf8mb4;
USE dessert;
SOURCE schema.sql;
~~~

## 部署应用

在 [application.yaml](src/main/resources/application.yaml) 设置 MySQL 连接。使用 JDK 8 和 Maven 导入后配置 DRUID_USERNAME、DRUID_PASSWORD，启动 cn.DessertApplication，访问 http://localhost:8080/ 。短信服务需要 SMS_APP_ID 和 SMS_APP_KEY。支付只使用自有沙箱参数。

请勿将本机数据库口令提交到仓库。

## 功能检查

录入一款测试蛋糕，设置单价和库存。从前台选择数量并创建订单，核对单价、数量及订单合计。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
