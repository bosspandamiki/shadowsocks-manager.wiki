Docker
------

#### 创建数据库文件夹

        mkdir db

#### 创建配置文件

        vim config.js

#### 创建日志文件夹

        mkdir logs

配置文件内容请[参考这里](https://github.com/gyteng/shadowsocks-manager/blob/master/config.js.sample)

#### 运行

        docker run -idt -p 6003:6003 -v $(pwd)/db:/data/db -v $(pwd)/logs:/root/shadowsocks-manager/logs -v $(pwd)/config.js:/root/shadowsocks-manager/config.js --name ssmgr gyteng/ssmgr
        docker exec ssmgr /bin/sh /root/start.sh

#### 使用

打开浏览器输入

        http://yourvpswebsiteaddress:6003/

即可开始使用了

[[https://github.com/gyteng/shadowsocks-manager/blob/master/wiki/img/home.png|width=360px]]

