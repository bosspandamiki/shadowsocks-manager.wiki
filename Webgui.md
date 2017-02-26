本文描述webgui插件的详细使用方法。

# 安装

1. 安装`shadowsocks`，强烈推荐使用 libev 版本

2. 安装`Node.js` 6.* 或更高版本

3. 安装`ssmgr`

    `npm i -g shadowsocks-manager`

# 使用

假设有3台 VPS，ip地址分别为：

```
1.1.1.1  
2.2.2.2  
3.3.3.3
```

1. 在每台机上启动`shadowsocks`，需要指定 manager address：

    `ss-manager -m aes-256-cfb -u --manager-address 127.0.0.1:4000`

2. 在每台机的`~/.ssmgr`路径下新建配置文件`ss.yml`，内容如下：

    ```
    type: s
    empty: false
    shadowsocks:
      address: 127.0.0.1:4000
      # 这里的地址和端口需要跟上一步的 --manager-address 参数保持一致
    manager:
      address: 0.0.0.0:4001
      password: '123456'
    db: 'ss.sqlite'
    ```

3. 在每台机的启动`ssmgr`：

    `ssmgr -c ss.yml`

4. 然后是使用 webgui 这个 plugin，这部分可以在3台机的其中一台运行，也可以运行在其他位置，本文假设运行在`1.1.1.1`这台机上，首先在路径`~/.ssmgr`下添加配置文件`webgui.yml`：

    ```
    type: m
    empty: false

    manager:
      address: 1.1.1.1:4001
      password: '123456'
      # 这部分的端口和密码需要跟上一步 manager 参数里的保持一致
    plugins:
      flowSaver:
        use: true
      user:
        use: true
      account:
        use: true
        pay:
          hour:
            price: 0.03
            flow: 500000000
          day:
            price: 0.5
            flow: 7000000000
          week:
            price: 3
            flow: 50000000000
          month:
            price: 10
            flow: 200000000000
      email:
        use: true
        username: 'username'
        password: 'password'
        host: 'smtp.your-email.com'
        # 这部分的邮箱和密码是用于发送注册验证邮件，重置密码邮件使用的
      webgui:
        use: true
        host: '0.0.0.0'
        port: '80'
        site: 'http://yourwebsite.com'
      alipay:
        use: true
        appid: 2015012108272442
        notifyUrl: ''
        merchantPrivateKey: 'xxxxxxxxxxxx'
        alipayPublicKey: 'xxxxxxxxxxx'
        gatewayUrl: 'https://openapi.alipay.com/gateway.do'

    db: 'webgui.sqlite'
    ```

5. 然后再启动一个`ssmgr`，就可以运行webgui了：

    `ssmgr -c webgui.yml`

6. 如果上面的配置一切正常的话，打开`http://yourwebsite.com`就可以看到注册界面了，注册一个帐号，首个注册的帐号即为管理员

    ![signup](https://github.com/shadowsocks/shadowsocks-manager/blob/master/wikiImage/signup.png)

7. 管理员登录后，在“服务器”菜单里已经有一个名为 default 的服务器，就是刚刚配置的 1.1.1.1 这个ip的，下面要把另外两个服务器也添上去，端口和密码要跟第二步配置文件里的 manager 一项保持相同：

    ![addServer](https://github.com/shadowsocks/shadowsocks-manager/blob/master/wikiImage/addServer.png)

8. 添加服务器以后，在“账号”菜单里可以添加 shadowsocks 账号了，添加之后3个服务器都会自动生效：

    ![addAccount](https://github.com/shadowsocks/shadowsocks-manager/blob/master/wikiImage/addAccount.png)

# 配置文件参数解释