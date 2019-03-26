##1.Erlang与RabbitMQ  
bash
sudo apt-key adv --keyserver "hkps.pool.sks-keyservers.net" --recv-keys "0x6B73A36E6026DFCA"
'''
-2 sudo apt-get install apt-transport-https
-3 sudo vi /etc/apt/sources.list.d/bintray.erlang.list
   编辑 deb https://dl.bintray.com/rabbitmq/debian $distribution $component

       deb https://dl.bintray.com/rabbitmq/debian xenial erlang-20.x

-4 sudo vi /etc/apt/preferences.d/erlang
   编辑 # /etc/apt/preferences.d/erlang

Package: erlang*
Pin: release o=Bintray
Pin-Priority: 1000

-5 sudo vi /etc/apt/sources.list.d/bintray.rabbitmq.list

deb https://dl.bintray.com/rabbitmq-erlang/debian xenial erlang
deb https://dl.bintray.com/rabbitmq/debian xenial main

-6 sudo apt-get update
-7 sudo apt-get install rabbitmq-server

详细 https://www.rabbitmq.com/install-debian.html

创建用户
-8 sudo rabbitmqctl add_user user password
-9 sudo rabbitmqctl set_user_tags user administrator

赋予权限
-10 sudo rabbitmqctl set_permissions user ".*" ".*" ".*"

查看
-11 sudo rabbitmqctl list_user_permissions user
-12 sudo rabbitmqctl list_users

web端 访问 hostname:15672
-13 sudo rabbitmq-plugins enable rabbitmq_management

mongodb

-1 sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4
-2 sudo vi /etc/apt/sources.list.d/mongodb-org-4.0.list
编辑 deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/4.0 multiverse
-3 sudo apt-get update
-4 sudo apt-get install -y mongodb-org

详见 https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/

权限
-5 mongo
-6 use admin
-7 db.createUser({user:"user", pwd:"password", roles:[{role:"__system", db:"admin"}]})
-8 sudo vi /etc/mongod.conf
-10 security:
    authorization: enabled

2.python

celery

3.go

-1 curl -o ./go1.12.1.linux-amd64.tar.gz https://dl.google.com/go/go1.12.1.linux-amd64.tar.gz
-2 sudo tar -C /usr/local -xzf go1.12.1.linux-amd64.tar.gz
-3 sudo vi $HOME/.profile
 编辑 export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin
-4 source $HOME/.profile

prometheus

-1 go get github.com/prometheus/prometheus/cmd/...
-2 prometheus --config.file=your_config.yml
-3 web端 访问 hostname:9090

详细见 https://github.com/prometheus/prometheus

pushgateway

-1 download https://github.com/prometheus/pushgateway/releases
-2 nohup ./pushgateway &
-3 web端 访问 hostname:9091

详细见 https://github.com/prometheus/pushgateway

rabbitmq-exporter
-1 download
-2 RABBIT_USER=user RABBIT_PASSWORD=password OUTPUT_FORMAT=JSON PUBLISH_PORT=9099 RABBIT_URL=http://localhost:15672 nohup ./rabbitmq_exporter &
-3 web端 访问 hostname:9099

详细见 https://github.com/kbudde/rabbitmq_exporter

4.grafana
-1 wget https://dl.grafana.com/oss/release/grafana_6.0.2_amd64.deb 
-2 sudo dpkg -i grafana_6.0.2_amd64.deb
-3 web端 访问 hostname:3000
-4 配置数据源 prometheus 
-5 导入celery metrics模板 
-6 导入RabbitMQ 模板
