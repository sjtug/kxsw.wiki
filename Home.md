# Get Through the Firewall in Scientific Method

English is more proper for such kind of information, so Chinese written before is deprecated. Any supplements would be welcome. :)

With so many methods to cross the wall, here we only discuss some efficient and novel methods.  
**oagentG** was widely used in Mainland China, but it has been severely interfered by wall since June 2014. At the same time, lots of VPNs are interfered and cannot work properly.

You can refer [科学上网的最佳实践](https://github.com/sjtug/kxsw/wiki/Best-Practice) for best practice.

## Proxy

shadowsocks(socks5) is recommended. You should buy your own VPS to serve shadowsocks for privacy.

### Shadowsocks(socks5)

- [Shadowsocks](http://shadowsocks.org/en/index.html) is an efficient way to cross the wall.  
- [shadowsocks-libev](https://github.com/madeye/shadowsocks-libev) takes few CPU and memory, which is the most suitable for low-end system such as Raspberry PI.
- [shadowsocks-go](https://github.com/shadowsocks/shadowsocks-go) is a go port of shadowsocks, whose protocol is compatible with the original shadowsocks.

### v2ray(socks5 + HTTP)
An universal proxy solution supporting multiple protocols including shadowsocks, VMess(Recommended), socks5 and HTTP.

 - [Official Website](https://www.v2ray.com/zh_cn/)

### goproxy(socks5 + HTTP)

- [shell909090/goproxy](https://github.com/shell909090/goproxy) - Yet another proxy.

### COW(socks5 + HTTP)

[cow](https://github.com/cyfdecyf/cow), an Swiss Army Knife for simplifying your deployment with proxy. You can use many parent proxies for load balance, which would mitigate the interference by wall. Recommended for university since we should access some scholar database.

- Windows 32 bit - [cow-win32-0.9.6.zip](https://github.com/sjtug/kxsw/files/102710/cow-win32-0.9.6.zip)
- Windows 64 bit - [cow-win64-0.9.6.zip](https://github.com/sjtug/kxsw/files/102712/cow-win64-0.9.6.zip)

## VPN - (not recommended for newbie)

VPN combined with customized route tables such as [chnroutes - Scripts to generate special routes for china ips](https://code.google.com/p/chnroutes/) would be better.

- [ShadowVPN 使用说明 · clowwindy/ShadowVPN Wiki](https://github.com/clowwindy/ShadowVPN/wiki/ShadowVPN-%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)
- [gohop](https://github.com/bigeagle/gohop), an VPN implementation against censorship and intelligent package inspection.
- AnyConnect is developed by Cisco based on its own protocol. Server could be set up with third-party open-source version `ocserv`([On ubuntu](https://fewspider.github.io/2015/08/16/ubuntu-ocserv-deploy.html) or [on debian](http://www.fanyueciyuan.info/fq/ocserv-debian.html) or [in docker](https://github.com/wppurking/ocserv-docker)). Cisco's clients are provided on all platforms and most of them are open-source. If you are skeptical about it [OpenConnect](www.infradead.org/openconnect/) could be another choice.

## DNS

* [clowwindy/ChinaDNS](https://github.com/clowwindy/ChinaDNS) - Recommended!
* [DNSCrypt | OpenDNS](http://www.opendns.com/about/innovations/dnscrypt/) - not friendly for CDN

### Google   

**Notice: Access Google by modifying hosts is time consuming and inefficient in nowadays.**  
Access Google via **IPV6(hosts)** with **https** do not work now for middle attacks.

## toolchain - Cache + Load Balance + HTTP + pure DNS

```
shadowsocks server(server outside China) <==> haproxy <==> shadowsocks client(server outside China) <==> cow
```

- [**RECOMMENDED**]shadowsocks-libev(server and client) + cow(client) + chinadns(pure DNS)
- [cow](https://github.com/cyfdecyf/cow)
- [squid3+polipo use sock5](https://xijie.wordpress.com/2011/05/28/)  
- [Polipo - Wikipedia](http://en.wikipedia.org/wiki/Polipo)  
- [Polipo — a caching web proxy](http://www.pps.univ-paris-diderot.fr/~jch/software/polipo/)  
- [jech/polipo](https://github.com/jech/polipo)  
- [HAProxy - Wikipedia](http://en.wikipedia.org/wiki/HAProxy)  
- [HAProxy - The Reliable, High Performance TCP/HTTP Load Balancer](http://www.haproxy.org/)  
- MAC OS X - [GoAgentX-v2.3.7.dmg.zip](https://github.com/sjtug/kxsw/files/102731/GoAgentX-v2.3.7.dmg.zip)
