# 科学上网的最佳实践  

文中涉及的一些名词如有不懂或者没有提供链接的地方可参考[sjtug/kxsw Wiki](https://github.com/sjtug/kxsw/wiki)，以后我再慢慢完善。  

## 代理方案  

代理一般分为两种，工作在会话层的socks和工作在应用层的http/https. socks支持的协议较多，试用范围较广。http/https则只支持http协议，FTP不在支持范围，虽然支持的协议不多，但是其灵活性较高，因此在这里重点推荐。方案为shadowsocks(后端)+cow(前端)，网络拓扑示意图如下：  

```
+-------------------------------------+
|       Server A(大陆以外)             |
|    运行shadowsocks-libev服务端       |
| 对外提供的SS IP为ip1.com，端口为port1 |
+--------------+----------------------+
               |
               |
               |
+--------------+-------------------------------------------+
|     Server B(大陆)                                        |
| 运行shadowsocks-libev客户端 <----> 运行cow(http/https代理) |
| shadowsocks-libev客户端配置文件处填入IP/PORT及加密方式/密码 |
|                 cow中的代理填入socks5代理端口              |
|                 为了解决DNS污染可增加dnscrypt-proxy        |
+----------------------------------------------------------+
```
Server A需要在大陆以外，最近Digitalocean免费送学生110刀，抓紧喽～  不了解的请移步[digitalocean VPS 把玩 | Less is More](http://blog.billryan.me/posts/2014/10/digitalocean-test.html)。  
Server B推荐使用实验室内部的服务器，关于实验室内部服务器的搭建方案可参考[高校实验室环境下的服务器部署小议 | Less is More](http://blog.billryan.me/posts/2014/09/server-for-lab.html)。 

shadowsocks有很多种实现方式，其中最节省资源的非shadowsocks-libev莫属，其实shadowsocks-go也不错。接下来说下具体操作步骤：  

1. 首先确认shadowsocks代理能正常使用，注意测试时为socks5代理，不要和后面的http/https代理混淆了。  
2. 在cow处填入shadowsocks客户端提供的端口。具体配置文件可参考cow的主页。
3. 推荐使用Chrome+switchsharp或者Firefox+Autoproxy或者其他代理插件，方便测试和切换。


在实验室内部服务器上可使用Linux搭建，发行版推荐Archlinux。

## VPN-Gohop  

## VPN+路由表定制

