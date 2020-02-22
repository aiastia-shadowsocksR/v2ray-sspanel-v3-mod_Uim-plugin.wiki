一.文中涉及gayhub项目
1.ssp前端
https://github.com/GeekQu/ss-panel-v3-mod_Uim

2.免费rico后端4.19，更好体验建议买收费版本
（小鸡厂养大了再去买收费版本）

https://github.com/hentaipzl/v2ray-sspanel-v3-mod_Uim-plugin

3.中转脚本（支持域名）
https://github.com/hentaipzl/iptablesUtils

4.文中使用系统为centos7
感谢以上作者

1.ssp前端
自己去康官方wiki食用(需要代理）
https://wiki.sspanel.host/

2.V2后端docker对接（划重点）
2.1前端地址填写
现在我建议是ws，或者wss（ws+tls），如果你觉得你脸白当我没说过,其他方式参考上面链接文档。

1.纯ws前端怎么填？

www.google.com;10550;16;ws;;path=/v2ray|host=xuexi.cn
解释：

www.google.com是指向你服务器的域名

10550 V2连接使用的端口

16 额外ID默认即可

ws 伪装方式

16；ws；空；path 留空处因为不使用wss

path=/v2ray 路径，保持默认即可

host=xuexi.cn 伪装的域名

2.wss（ws+tls）怎么填？

www.goole.com;;16;tls;ws;path=/v2ray|host=www.goole.com
注意了www.google.com必须是你自己指向服务器的域名（申请tls证书）

为啥不指定端口？tls默认的443

目前的逻辑是

如果为外部链接的端口是0或者不填，则默认监听本地127.0.0.1:inside_port
如果外部端口设定不是 0或者空，则监听 0.0.0.0:外部设定端口，此端口为所有用户的单端口，此时 inside_port 弃用。
默认使用 Caddy 镜像来提供 tls，控制代码不会生成 tls 相关的配置。Caddyfile 可以在Docker/Caddy_V2ray文件夹里面找到。
Nat🐔，如果要用ws+tls，则需要使用outside_port=xxx，php后端会生成订阅时候，使用outside_port覆盖port部分。 outside_port是内部映射端口， 建议内网和外网的两个端口数值一致。
(逻辑内容为复读）

2.2端后
事前关闭防火墙

systemctl stop firewalld.service
安装docker

docker version > /dev/null || curl -fsSL get.docker.com | bash
安装完成重启一遍docker

service docker restart
docker安装v2后端

mkdir v2ray-agent  &&  \
cd v2ray-agent && \
curl https://raw.githubusercontent.com/hentaipzl/v2ray-sspanel-v3-mod_Uim-plugin/master/install.sh -o install.sh && \
chmod +x install.sh && \
bash install.sh
（看不懂上面linux命令建议买本书）

mu_key是你前端设置的，在.config.php里面

上面docker脚本有提示的，看不懂英文建议买本牛津词典

ws选docker
wss选docker_caddy
接不上的看看log（ 看不懂英文建议买本牛津词典 ）

看看叫啥名字

docker container ls
查看log

docker logs -f dockername
举例：

docker logs -f v2rayagent_v2ray_1
3.开启中转
在你国内鸡里面执行（记得关防火墙）

wget -qO natcfg.sh http://arloor.com/sh/iptablesUtils/natcfg.sh && bash natcfg.sh
这下舒服了，全是中文

在前端地址上加

|outside_port=2333|server=cao.ni.ma
举例

www.goole.com;;16;tls;ws;path=/v2ray|host=www.goole.com|outside_port=2333|server=cao.ni.ma
前端就会使用server的地址加它的端口