# Linux Web服务器

## 实验环境

- Ubuntu 22.04
- Nginx
- VeryNginx
- Wordpress 4.7
- DVWA

## 实验要求

### 基本要求

* 在一台主机（虚拟机）上同时配置[Nginx](http://nginx.org/)和[VeryNginx](https://github.com/alexazhou/VeryNginx)
    * VeryNginx作为本次实验的Web App的反向代理服务器和WAF
    * PHP-FPM进程的反向代理配置在nginx服务器上，VeryNginx服务器不直接配置Web站点服务
* 使用[Wordpress](https://wordpress.org/)搭建的站点对外提供访问的地址为： http://wp.sec.cuc.edu.cn 
* 使用[Damn Vulnerable Web Application (DVWA)](http://www.dvwa.co.uk/)搭建的站点对外提供访问的地址为： http://dvwa.sec.cuc.edu.cn


### 安全加固要求
* 使用IP地址方式均无法访问上述任意站点，并向访客展示自定义的**友好错误提示信息页面-1**
* [Damn Vulnerable Web Application (DVWA)](http://www.dvwa.co.uk/)只允许白名单上的访客来源IP，其他来源的IP访问均向访客展示自定义的**友好错误提示信息页面-2**
* 在不升级Wordpress版本的情况下，通过定制[VeryNginx](https://github.com/alexazhou/VeryNginx)的访问控制策略规则，热修复[WordPress \< 4.7.1 - Username Enumeration](https://www.exploit-db.com/exploits/41497/)
* 通过配置[VeryNginx](https://github.com/alexazhou/VeryNginx)的Filter规则实现对[Damn Vulnerable Web Application (DVWA)](http://www.dvwa.co.uk/)的SQL注入实验在低安全等级条件下进行防护

### VeryNginx配置要求

* [VeryNginx](https://github.com/alexazhou/VeryNginx)的Web管理页面仅允许白名单上的访客来源IP，其他来源的IP访问均向访客展示自定义的**友好错误提示信息页面-3**
* 通过定制[VeryNginx](https://github.com/alexazhou/VeryNginx)的访问控制策略规则实现：
    * 限制DVWA站点的单IP访问速率为每秒请求数 < 50
    * 限制Wordpress站点的单IP访问速率为每秒请求数 < 20
    * 超过访问频率限制的请求直接返回自定义**错误提示信息页面-4**
    * 禁止curl访问

## 实验过程

### 一、环境搭建

#### 安装Nginx

首先需要更新系统的apt源，然后开始安装Nginx
```bash
sudo apt update && sudo apt install -y nginx
```

![alt text](img/1.png)

通过命令查看Nginx的状态
```bash
sudo systemctl status nginx
```
显示如图，说明Nginx已经启动成功

![alt text](img/2.png)

查看机器中80端口的信息，通过以下的命令可以看出有无root权限给命令执行带来的影响
```bash
ss -lntp | grep 80
sudo ss -lntp | grep 80
```

![alt text](img/3.png)

此时在虚拟机的浏览器中访问虚拟机的本地ip`http://127.0.0.1`，可以看到Nginx的默认页面

![alt text](img/4.png)

查看nginx日志，可以发现虚拟机对Nginx的访问
```bash
tail -F /var/log/nginx/access.log
```

![alt text](img/5.png)

为了避免之后的端口冲突，我们这里需要将Nginx配置文件中的监听端口从默认的80端口改为8080端口

先备份配置文件，避免错误，这里需要注意目录为`/etc/nginx/sites-available`

```bash
sudo cp default default.bak
vim default
```

![alt text](img/6.png)

将监听端口80改为8080，查看修改前后的差异
```bash
vimdiff default default.bak
```

![alt text](img/7.png)

测试一下配置文件是否正确
```bash
sudo nginx -t
```
当显示如下信息时，说明配置文件正确

![alt text](img/8.png)

重启Nginx，使配置生效，并且查看80端口的信息
```bash
sudo systemctl restart nginx
sudo ss -lntp | grep 80
```

![alt text](img/9.png)

#### 安装VeryNginx

从github上拉取VeryNginx的源码
```bash
proxychains4 git clone https://github.com/alexazhou/VeryNginx.git
```

![alt text](img/10.png)

安装VeryNginx所需的gcc等开发环境
```bash
sudo apt install -y build-essential
```

![alt text](img/11.png)

测试gcc安装情况
```bash
gcc -v
```

![alt text](img/12.png)

安装所需的dev包
```bash
sudo apt install -y libssl3 libssl-dev libpcre3 libpcre3-dev zlib1g-dev
```

这里可能会出现如下图所示的问题，因为需要安装`libssl1.1`而不是`libssl3`

![alt text](img/13.png)

如何知道是哪个包出现了问题呢？可以通过`apt search`命令来查找
```bash
apt search libssl
```

![alt text](img/14.png)

修改代码之后安装，安装成功

![alt text](img/15.png)

安装完依赖之后，进入VeryNginx的目录，执行安装脚本
```bash
sudo python3 install.py install all
```

![alt text](img/16.png)

安装成功的结果如下

![alt text](img/17.png)

查看VeryNginx的配置文件
```bash
sudo /opt/verynginx/openresty/nginx/sbin/nginx -t
```

出现如下信息，说明配置文件正确

![alt text](img/18.png)

再次启动VeryNginx，`echo $?`可以查看上一个返回值，若为0则表示命令执行成功
```bash
sudo /opt/verynginx/openresty/nginx/sbin/nginx
echo $?
```

![alt text](img/19.png)

此时访问`http://127.0.0.1`，可以看到VeryNginx的默认页面

![alt text](img/20.png)

现在通过虚拟机的浏览器访问VeryNginx的管理页面，地址为`http://127.0.0.1/verynginx/index.html`

![alt text](img/21.png)

进入管理页面后，可以看到如下的界面，主要是一些连接情况的可视化

![alt text](img/22.png)

假如无法保存配置，根据Github仓库的wiki提示，需要修改`/opt/verynginx/openresty/nginx/conf/nginx.conf`文件的权限
```bash
sudo chmod -R 777 /opt/verynginx/verynginx/config
```

#### 安装Wordpress

为了安装Wordpress这个CMS系统，我们需要先安装对应的环境
首先安装php-fpm，这里我们使用的是7.2版本，我们需要在apt源中添加对应的ppa
```bash
sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt install php7.2-fpm
```

![alt text](img/23.png)

![alt text](img/24.png)

接下来安装wordpress 4.7.1，先拉取压缩包
```bash
wget https://wordpress.org/wordpress-4.7.1.zip
```

解压缩
```bash
unzip ./wordpress-4.7.1.zip
```

![alt text](img/25.png)

在nginx的配置文件中添加php-fpm的配置
```bash
cd /etc/nginx/sites-available/
sudo vim default
```
```nginx
location / {
    try_files $uri$uri/ /index.php?$args;
}

location ~ \.php$ {
    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/run/php/php7.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
```

![alt text](img/26.png)

更改配置后，查看php-fpm的状态
```bash
sudo systemctl status php7.2-fpm.service
```

![alt text](img/27.png)

将之前解压缩的wordpress文件夹复制到nginx的根目录下
```bash
cd /var/www/html/
sudo cp -r /home/cuc/wordpress/* ./
```

重启nginx
```bash
sudo nginx -t
sudo nginx -s reload
```

可以在nginx根目录下添加一个`test.php`文件，用于测试php-fpm是否正常工作
```bash
sudo vim test.php
```
具体内容如下
```php
<?php 
phpinfo();
```

（在做到这一步的时候，我虚拟机的火狐浏览器炸了，搭建的环境状态正常，但是网页进不去，所以配置了虚拟机和主机的ssh连接，在主机上，虚拟机的ip地址为）
在主机的浏览器中访问http://192.168.56.103:8080/test.php

![alt text](img/28.png)

测试成功

现在我们需要配置Wordpress的数据库，首先安装mariadb
```bash
sudo apt install -y mariadb-server
```

![alt text](img/29.png)

安装php7.2的mysql扩展
```bash
sudo apt install -y php7.2-mysql php7.2-mbstring php7.2-xml php7.2-json
```

![alt text](img/31.png)

登录mysql
```sql
mysql -u root -p
``` 

![alt text](img/32.png)

创建数据库wordpress，用户wordpress，并授权
```sql
CREATE DATABASE wordpress;
CREATE USER 'wordpress'@'localhost' IDENTIFIED BY '123';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

![alt text](img/33.png)

设置html下的文件权限
```bash
sudo chown -R www-data:www-data /var/www/html/
```

从示例配置文件中复制一份配置文件
```bash
sudo cp wp-config-sample.php wp-config.php
```

从[https://api.wordpress.org/secret-key/1.1/salt/](https://api.wordpress.org/secret-key/1.1/salt/)获取salt，并填写到配置文件中

![alt text](img/34.png)

在配置文件中填写数据库信息
```bash
sudo vim wp-config.php
```

![alt text](img/35.png)

此时访问`http://192.168.56.103:8080/wp-admin/setup-config.php`，可以看到Wordpress的安装界面，在这里填写站点的信息

![alt text](img/36.png)

配置完成后，可以进入Wordpress的站点

![alt text](img/37.png)

但是这里有很多资源没有成功加载，这是因为Nginx的配置文件中没有配置静态资源的缓存，我们需要修改nginx配置文件
```bash
sudo vim /etc/nginx/sites-available/default
```
在`server`块中添加如下内容
```nginx
location ~* \.(js|css|png|jpg|jpeg|gif|ico)$ {
    expires 30d;
    add_header Pragma public;
    add_header Cache-Control "public, must-revalidate, proxy-revalidate";
}
```

![alt text](img/39.png)

重启nginx
```bash
sudo nginx -t
sudo nginx -s reload
```
现在再次访问Wordpress站点，可以看到资源正常加载
![alt text](img/38.png)

在主机的host文件中添加域名解析，并且在终端中使用Ping命令测试是否解析成功
```bash
192.168.56.103 wp.sec.cuc.edu.cn
192.168.56.103 dvwa.sec.cuc.edu.cn
192.168.56.103 vn.sec.cuc.edu.cn # 用于VeryNginx管理的域名
```

![alt text](img/40.png)

#### 安装DVWA
先下载DVWA的压缩包，网址为[DVWA](https://sourceforge.net/projects/dvwa.mirror/)

将压缩包传到虚拟机中
```bash
scp .\dvwa.zip cuc@cuc:/home/cuc
```

解压缩dvwa.zip，并将文件复制到`/var/www/dvwa/`
```bash
sudo cp -r /home/cuc/digininja-DVWA-34a10d4/* /var/www/dvwa/
```

配置DVWA在Nginx中的站点，先在`/etc/nginx/sites-available/`中复制一份默认配置文件
```bash
sudo cp default dvwa
```

修改配置文件，设置域名为`dvwa.sec.cuc.edu.cn`
```bash
sudo vim dvwa
```

![alt text](img/60.png)

设置软链接，将配置文件链接到`/etc/nginx/sites-enabled/`中
```bash
sudo ln -s /etc/nginx/sites-available/dvwa /etc/nginx/sites-enabled/dvwa
```

![alt text](img/42.png)

重启nginx，网站就可以访问了

![alt text](img/43.png)

但是提示缺少配置文件，这是因为DVWA的配置文件`config.inc.php`需要手动复制一份
```bash
sudo cp config/config.inc.php.dist config/config.inc.php
```
在dvwa的配置文件中，设置数据库的用户名和密码
```bash
sudo vim config.inc.php
```

![alt text](img/44.png)

创建数据库并登录

![alt text](img/45.png)
![alt text](img/46.png)

### 二、完成基本要求

#### 配置反向代理
在VeryNginx的管理页面中的规则匹配中，添加两个站点，分别为`wp.sec.cuc.edu.cn`和`dvwa.sec.cuc.edu.cn`，设置匹配规则为`Host`

![alt text](img/47.png)

配置UpStream，将两个站点的地址填写进去，这里我同时配置了VeryNginx的管理页面的地址

![ ](img/48.png)

配置Proxy Pass，匹配规则为第一步设置的对应规则，UpStream为第二步设置的对应UpStream

![alt text](img/49.png)

查看配置反向代理的效果，不再需要输入端口号

![alt text](img/50.png)
![alt text](img/51.png)

### 三、安全加固

* 使用IP地址方式均无法访问上述任意站点，并向访客展示自定义的**友好错误提示信息页面-1**
    1. 设置VeryNginx的访问控制策略规则，分别设置匹配规则（Host ≈ `192.168.56.103`），自定义响应界面（响应码403）以及过滤器filter

    ![alt text](img/52.png)
    ![alt text](img/53.png)
    ![alt text](img/54.png)
    ![alt text](img/55.png)

* Damn Vulnerable Web Application (DVWA)只允许白名单上的访客来源IP，其他来源的IP访问均向访客展示自定义的**友好错误提示信息页面-2**
    1. 设置VeryNginx的访问控制策略规则，分别设置匹配规则（IP != `192.168.56.5` && Host ≈ `dvwa.sec.cuc.edu.cn`），自定义响应界面（响应码403）以及过滤器filter，这里我以`192.168.56.5`为示例白名单ip，实际本机的IP为`192.168.56.1`
    
    ![alt text](img/56.png)
    ![alt text](img/57.png)
    ![alt text](img/58.png)

    2. 最终效果
    
    ![alt text](img/59.png)

* 在不升级Wordpress版本的情况下，通过定制VeryNginx的访问控制策略规则，**热修复**WordPress < 4.7.1 - Username Enumeration
    1. 未修复前

    ![alt text](img/61.png)

    2. 修复过程
    设置VeryNginx的访问控制策略规则，分别设置匹配规则（URI ≈ `wp-json/wp/v2`），设置响应码404以及过滤器filter
    
    ![alt text](img/62.png)
    ![alt text](img/63.png)
    
    3. 修复后
    ![alt text](img/64.png)

* 通过配置VeryNginx的Filter规则实现对Damn Vulnerable Web Application (DVWA)的SQL注入实验在低安全等级条件下进行防护
    1. 设置VeryNginx的访问控制策略规则，分别设置匹配规则，设置响应码403以及过滤器filter

    ![alt text](img/65.png)
    ![alt text](img/66.png)

    2. 添加规则后，初级难度下无法进行sql注入
    ![alt text](img/67.png)

### 四、VeryNginx配置要求

* [VeryNginx](https://github.com/alexazhou/VeryNginx)的Web管理页面仅允许白名单上的访客来源IP，其他来源的IP访问均向访客展示自定义的**友好错误提示信息页面-3**
    1. 设置VeryNginx的访问控制策略规则，分别设置匹配规则，设置响应码403以及过滤器filter

    ![alt text](img/68.png)
    ![alt text](img/69.png)
    ![alt text](img/70.png)

* 通过定制VeryNginx的访问控制策略规则实现：限制DVWA站点的单IP访问速率为每秒请求数 < 50，限制Wordpress站点的单IP访问速率为每秒请求数 < 20，超过访问频率限制的请求直接返回自定义**错误提示信息页面-4**
    1. 先设置对应的规则

    ![alt text](img/71.png)
    ![alt text](img/72.png)

    2. 安装ab工具
        ```bash
        sudo apt update && sudo apt install apache2-utils 
        ```

    3. 使用ab工具进行压力测试，这里记得需要先编辑虚拟机的host，添加对应的域名解析
        ```bash
        ab  -c 10 -n 100 http://wp.sec.cuc.edu.cn/
        ```

    4. 实际效果如图
    ![alt text](img/73.png)

* 禁止curl访问
    1. 设置规则
    
    ![alt text](img/74.png)
    ![alt text](img/75.png)

    2. 实际效果
    ![alt text](img/76.png)

## 实验问题
1. **登录wordpress后，网站会重定向到/wp-admin/，无法登录，经查阅资料后发现报错“重定向次数过多”**
解决方法：
执行
    ```bash
    sudo vim /etc/nginx/sites-available/default
    ```
    打开nginx配置文件，在文件中添加如下代码：
    ```nginx
    location /wp-admin/ {
    if ($http_cookie ~* "wordpress_logged_in_[^;]+;") {
        rewrite ^/wp-admin/?(.*)$/wp-admin/index.php?$1 last;
    }
    }
    ```
    重启nginx，重加载nginx之后登录wordpress，解决问题。

2. **环境配置问题**
在配置dvwa时出现报错，配置页面均为forbidden，最后发现是因为nginx的dvwa配置文件中的index变量中index.php没有被添加,添加后便可正常访问

## 参考资料

* [强大友好的Nginx扩展：VeryNginx](https://blog.csdn.net/2401_83063795/article/details/139224880?utm_medium=distribute.pc_relevant.none-task-blog-2~default~baidujs_utm_term~default-0-139224880-blog-139321561.235^v43^pc_blog_bottom_relevance_base5&spm=1001.2101.3001.4242.1&utm_relevant_index=3)

* [wordpress如何访问网页时显示域名不显示ip](https://blog.csdn.net/weixin_34323858/article/details/92550259)

* [Apache Bench (ab) 工具文档](https://httpd.apache.org/docs/2.4/programs/ab.html)

* [wordpress](https://www.exploit-db.com/exploits/41497)

* [参考李雄飞师哥的报告，在这也同时感谢师哥的答疑 | 2022-linux-public-excuses0217](https://github.com/CUCCS/2022-linux-public-excuses0217/blob/main/chap0x05/%E7%AC%AC%E4%BA%94%E7%AB%A0%EF%BC%9AWeb%E6%9C%8D%E5%8A%A1%E5%99%A8%EF%BC%88%E5%AE%9E%E9%AA%8C%EF%BC%89.md)

