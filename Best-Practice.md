# 科学上网的最佳实践  

## 代理方案  

代理一般分为两种，工作在会话层的socks和工作在应用层的http/https. socks支持的协议较多，试用范围较广。http/https则只支持http协议，FTP不在支持范围，虽然支持的协议不多，但是其灵活性较高，因此在这里重点推荐。方案为shadowsocks+cow，示意图如下：  

```
               shadowsocks-libev
VPS(大陆以外) <-------------------> cow
```