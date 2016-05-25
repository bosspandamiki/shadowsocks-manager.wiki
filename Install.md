Docker
------

#### 创建数据库文件夹

        mkdir db

#### 创建配置文件

        vim config.js

内容如下：

        exports.conf = {
            db: {
                host: '127.0.0.1',
                port: '27017',
                name: 'Shadowsocks-Manager'
            },
            admin: {
                email: 'youremail@gmail.com',
                password: '123456'
            },
            express: {
                port: 6000
            }
        };

#### 运行

        docker run -idt -p 6000:6000 -v $(pwd)/db:/data/db -v $(pwd)/config.js:/root/shadowsocks-manager/config.js --name ssmgr gyteng/ssmgr
        docker exec ssmgr /bin/sh /root/start.sh