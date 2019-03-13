# 项目部署步骤：

## 1，安装软件包
apt-get update

apt-get install git python3-pip virtualenv mysql-server mysql-client libmysqlclient-dev

## 2，配置mysql

### 配置utf8字符集：
 vim /etc/mysql/mysql.conf.d/mysqld.cnf

 在[mysqld]区域添加

 character_set_server=utf8

### 重启mysql：
service mysql restart

### 验证字符集是否生效：
 mysql -uroot

 show variables like '%char%'

### 创建项目数据库jobplus：
 create database jobplus;

 exit

## 3，部署前准备
 mkdir /srv/www

 cd /srv/www

 git clone https://github.com/louplus/jobplus10-9

### 配置pip使用豆瓣的源：
vim ~/.pip/pip.conf

    [global]
    index-url=https://pypi.douban.com/simple/
    [install]
    trusted-host=pypi.douban.com

### 配置venv环境：
export LC_ALL="en_US.UTF-8"

virtualenv -p python3 venv

source ./venv/bin/activate

### 安装依赖包：
pip3 install -r requirements.txt

cat requirements.txt

pip3 freeze

### 创建数据库表：
export FLASK_APP=manage.py

flask shell

from jobplus.app import db

db.create_all()

### 验证网站是否正常：
flask run

## 4，配置使用gunicorn：

pip3 install gunicorn

### 命令方式 - 开发阶段使用：
gunicorn -b '0.0.0.0:8080' -w 3 manage:app

绑定到 8080 端口 指定 worker 数量为CPU 核的2倍+1

运行：

gunicorn -c ./etc/gunicorn.py manage:app


### 配置文件的方式
vim /srv/www/jobplus10-9/etc/gunicorn.py

    import multiprocessing
    bind = '127.0.0.1:8080'
    workers = multiprocessing.cpu_count() * 2 + 1

运行:

gunicorn manage:app -c /srv/www/jobplus/etc/gunicorn.py

## 5，安装配置supervisor
apt-get install supervisor

cd /etc/supervisor/conf.d

vim jobplus.conf

    [program:jobplus]
    directory = /srv/www/jobplus10-9
    command = /srv/www/venv/bin/gunicorn manage:app -c /srv/www/jobplus10-9/etc/gunicorn.py
    autostart = true
    autorestart = true
    redirect_stderr = true
    stdout_logfile = /var/log/jobplus/supervisord.log

### 配置完成，重启supervisor：
service supervisor restart

### 查看相关进程：
  ps -ef | grep supervisord

  ps -ef | grep gunicorn

## 6，安装配置nginx
apt-get install nginx

vim /etc/nginx/sites-available/default

    proxy_pass http://127.0.0.1:8000;
    location /static {
        root /srv/www/jobplus10-9/jobplus;
        expires 3h;
        access_log off;
    }

service nginx restart