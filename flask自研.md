# ubantu 安装Mysql
## 安装Mysql
`sudo apt-get update`

`sudo apt-get install mysql-server`
## 配置mysql
`sudo mysql_secure_installation`
## 检查Mysql服务状态
`systemctl status mysql.service`
## 配置远程访问
`sudo mysql -uroot -p`

`GRANT ALL PRIVILEGES ON *.* TO root@localhost IDENTIFIED BY "123456"`
## 新建数据库
### 创建数据库
`create DATABASE demotest`
### 创建用户test1，密码123456,并允许test1可以从任意机器上登陆mysql的demotest数据库
`CREATE USER 'test1'@'%' IDENTIFIED BY 'md123456'; `
`GRAND ALL PRIVILEGES ON demotest.* to test1@"%" IDENTIFIED BY "123456"`
