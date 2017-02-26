本文描述webgui插件的详细使用方法。

# 安装

1. 安装`shadowsocks`，强烈推荐使用 libev 版本

2. 安装`Node.js` 6.* 或更高版本

3. 安装`ssmgr`

    `npm i -g shadowsocks-manager`

# 使用

假设有3台 VPS，ip地址分别为：

1.1.1.1  
2.2.2.2  
3.3.3.3

1. 在每台机上启动`shadowsocks`，需要指定 manager address：

    `ss-manager -m aes-256-cfb -u --manager-address 127.0.0.1:4000`

2. 在`~/.ssmgr`路径下新建配置文件`ss.yml`，内容如下：

    ```
    type: s
    empty: false
    shadowsocks:
      address: 127.0.0.1:4000
    manager:
      address: 0.0.0.0:4001
      password: '123456'
    db: 'ss.sqlite'
    ```

3. 启动`ssmgr`：
    `ssmgr -c ss.yml`

