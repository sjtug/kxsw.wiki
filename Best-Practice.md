# 科学上网的最佳实践  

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
+----------------------------------------------------------+
```
shadowsocks有很多种实现方式，其中最节省资源的非shadowsocks-libev莫属，其实shadowsocks-go也不错。
 ↑↓

## VPN-Gohop  

## VPN+路由表定制

