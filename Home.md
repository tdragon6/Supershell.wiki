# 简介

开发和测试环境：`Ubuntu 20.04 x86_64` `docker 23.0.1` `docker-compose 1.25.0`

Supershell采用docker-compose一键部署，容器启动顺序：`redis -> flask -> shell -> memfd -> nginx -> rssh`

对外开放的服务：
* **nginx**：**8888**，用以访问平台web界面
* **rssh**：**3232**，用以接收反弹shell的监听端口

只对内开放的服务：
* **redis**：**6379**，用以记录和操作连接的客户端数据
* **flask**：**5000**，提供web服务，通过nginx转发
* **shell**：**7681**，提供浏览器中访问的交互终端Shell，通过nginx转发
* **memfd**：**7682**，提供浏览器中访问的内存注入Shell，通过nginx转发

# 文档目录

## 开始使用

* [快速使用](https://github.com/tdragon6/Supershell/wiki/quick-use.md)
* [注意事项](https://github.com/tdragon6/Supershell/wiki/attention)

## Docker
* [Docker部署](https://github.com/tdragon6/Supershell/wiki/Docker-deploy)
* [Docker挂载](https://github.com/tdragon6/Supershell/wiki/Docker-volume)
* [版本更新](https://github.com/tdragon6/Supershell/wiki/update)

## 模块介绍
* [常用文件](https://github.com/tdragon6/Supershell/wiki/server-file)
* [客户端生成](https://github.com/tdragon6/Supershell/wiki/compile)
* [客户端列表](https://github.com/tdragon6/Supershell/wiki/client-list)
* [会话管理](https://github.com/tdragon6/Supershell/wiki/session-info)
    * [交互终端](https://github.com/tdragon6/Supershell/wiki/session-shell)
    * [文件管理](https://github.com/tdragon6/Supershell/wiki/session-file)
    * [内存执行](https://github.com/tdragon6/Supershell/wiki/session-memfd)
    * [进阶功能](https://github.com/tdragon6/Supershell/wiki/session-advanced)
* [备忘录](https://github.com/tdragon6/Supershell/wiki/note)
* [其他功能](https://github.com/tdragon6/Supershell/wiki/other)

## 本地功能
* [Sftp传输](https://github.com/tdragon6/Supershell/wiki/local-sftp)
* [端口转发](https://github.com/tdragon6/Supershell/wiki/local-port-forward)

## 问题

* [FAQs](https://github.com/tdragon6/Supershell/wiki/FAQs)
* [Issues](https://github.com/tdragon6/Supershell/wiki/Issues)