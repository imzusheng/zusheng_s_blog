<h1 align="center">zusheng's blog</h1>

<p align="center">
  <a href="https://zusheng.cc">zusheng.cc</a>
</p>

> 历史归档项目：旧域名 `*.zusheng.club`（原在线站点与图床）已下线，仅保留源码参考。最新项目见 [zusheng.cc](https://zusheng.cc)。

### 介绍

* 基于 vue3、markdown、ant-design、chart.js、nodejs、mongodb 搭建的博客系统
* 后台可视化，支持上传 markdown 转 html 并生成文章目录
* 适应 PC/移动端

### 目录结构

> 1. server 是服务器目录
> 2. public 是静态文件
> 3. src 是项目文件夹

### 运行流程

> 1. 克隆项目 `git clone https://github.com/imzusheng/zusheng_s_blog.git`
> 2. `./server/config` 是服务器配置文件，需要更改的有 mongodb 的链接 url、聚合数据的 apiKey
> 3. `cd ./server`，安装服务器依赖 `npm i`
> 4. 运行服务器 `nodemon index`（需安装 nodemon）
> 5. `cd 项目根目录`，安装依赖 `npm i`
> 6. 运行服务 `npm run serve`

### 测试账号

首次进入 `localhost:8080/pro` 时会提示初始化，自动生成账号 `admin`，密码 `123456`。

### 相关技术栈

* **Vue3**
* **VueCli4**
* **Node.js**
* **Ant Design Vue**
* **MongoDB**
* **koa2**
* **chart.js**
* **markdown-it**
* **jsonwebtoken**
