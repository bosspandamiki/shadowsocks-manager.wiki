### Ubuntu

安装Mongodb 3.2：[Install MongoDB Community Edition on Ubuntu](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)

安装Node 4.x：[nodesource](https://github.com/nodesource/distributions)

安装bower：

        npm install -g bower

下载项目：

        git clone https://github.com/gyteng/shadowsocks-manager.git

安装依赖库：

        cd shadowsocks-manager
        npm install
        bower install

重命名并修改配置文件：

        mv config.js.sample config.js

运行：

        node server.js