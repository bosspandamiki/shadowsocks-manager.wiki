#### 自动运行 ss-manager

在 s 端运行`ssmgr`时，只需加上一个`-r`的参数，便可省去运行`ss-manager`的步骤，默认为运行 libev 版，加密方式 aes-256-cfb：

```
ssmgr -c xxx.yml -r
ssmgr -c xxx.yml -r libev
ssmgr -c xxx.yml -r libev:aes-256-gcm
ssmgr -c xxx.yml -r python:aes-256-gcm
```

#### 使用Docker快速部署 s 端

1. 安装 Docker
2. 创建配置文件，这里假设路径为`/your/config/file/default.yml`

    ```
    type: s
    shadowsocks:
      address: 127.0.0.1:1234
    manager:
      address: 0.0.0.0:5678
      password: 'mypassword'
    db: 'db.sqlite'
    ```

3. 运行

    ```
    docker run \
        --name ssmgr \
        -idt \
        --restart always \
        -v /your/config/file:/root/.ssmgr \
        --net=host \
        gyteng/ssmgr \
        ssmgr -r libev:aes-256-cfb -c default.yml
    ```

4. 现在即可在 Web 端添加节点了

#### 自定义服务器显示地址

有时候，s 端的实际地址跟想要显示给用户的地址不相同，假设原本是`1.1.1.1`，想给用户显示`2.2.2.2`，只需在 Web 端编辑服务器，把地址写成`1.1.1.1:2.2.2.2`，这样 m 端实际通信的地址是冒号前面的部分，展示给用户的是冒号后面的部分。

#### 使用端口偏移功能

#### 自定义首页图标

#### 转发 smtp 协议