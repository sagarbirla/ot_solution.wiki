## # Setup Broker

apt-get update </br>


apt install python-pip </br>

apt-get install rabbitmq-server </br>



### Setup RabbitMQ
rabbitmqctl add_user <user> <user_password>

rabbitmqctl add_vhost test_broker_vhost

rabbitmqctl add_vhost test_backend_vhost

rabbitmqctl set_permissions -p test_broker_vhost <user> ".*" ".*" ".*"

rabbitmqctl set_permissions -p test_backend_vhost <user> ".*" ".*" ".*"

Restart RabbitMQ