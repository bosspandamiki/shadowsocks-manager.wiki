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
    docker run --name ssmgr -idt --restart always -v /your/config/file:/root/.ssmgr --net=host gyteng/ssmgr ssmgr -r
    ```

4. 现在即可在 Web 端添加节点了