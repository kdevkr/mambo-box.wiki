#### RabbitMQ 플러그인 추가
```shell
PS C:\Users\Mambo\docker\rabbitmq> docker compose exec rabbitmq bash
c54c337d7b84:/# ls
bin      etc      lib      mnt      plugins  root     sbin     sys      usr
dev      home     media    opt      proc     run      srv      tmp      var
c54c337d7b84:/# rabbitmq-plugins enable rabbitmq_mqtt
Enabling plugins on node rabbit@c54c337d7b84:
rabbitmq_mqtt
The following plugins have been configured:
  rabbitmq_management
  rabbitmq_management_agent
  rabbitmq_mqtt
  rabbitmq_prometheus
  rabbitmq_web_dispatch
Applying plugin configuration to rabbit@c54c337d7b84...
The following plugins have been enabled:
  rabbitmq_mqtt

started 1 plugins.
```