### CentOS

使用yum安装Mongodb 3.2：[Install MongoDB Community Edition on Red Hat Enterprise or CentOS Linux](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-red-hat/)

安装Node 4.x：[nodesource](https://github.com/nodesource/distributions)

安装bower：

        npm install -g bower

下载项目：

        git clone https://github.com/gyteng/shadowsocks-manager.git

安装依赖库：

        cd shadowsocks-manager
        npm install
        bower install(root用户请使用bower install --allow-root)

重命名并修改配置文件：

        mv config.js.sample config.js

运行：

        node server.js