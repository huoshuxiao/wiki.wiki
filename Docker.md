```
docker run -d -p 9090:8080 -p 1521:1521 wnameless/oracle-xe-11g
    -d Run container in background and print container ID
    -p Publish a container's port(s) to the host (default []) 
       host port : container port
    (wnameless/oracle-xe-11g) image name


docker run --name caishenye -d -p 27017:27017 -v /home/sunwenkun/Developer/docker.data:/data/db mongo --auth


container

    https://www.jianshu.com/p/2181b2e27021
    mongodb
        docker run --name caishenye -d -p 27017:27017 -v /home/sunwenkun/Developer/docker.data/caishenye.mongo:/data/db mongo --auth
        --auth 开启身份认证
        docker exec -it caishenye mongo admin

        db.createUser({ user: 'root', pwd: 'root123', roles: [ { role: "userAdminAnyDatabase", db: "admin" } ] });
        db.auth("root","root123");
        db.createUser({ user: 'root', pwd: 'root123', roles: [{ role: "readWrite", db: "caishenye" }] });


    RabbitMQ
    docker run --name rabbitmq -d -p 5672:5672 -p 15672:15672 rabbitmq:3-management
        container info
            port     : 5672
        admin page info
            url      : http://localhost:15672
            username : guest
            password : guest

    MySQL
    docker run --name mysql -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root mysql

    Bash into the running MySQL container:
    $ docker exec -it <container_name> /bin/bash
    Run MySQL client:
    $ mysql -uroot -p

    ELK 
    sebp/elk
    docker run -d --name elk -p 5601:5601 -p 9200:9200 -p 5044:5044 sebp/elk
    5601 (Kibana web interface).
    9200 (Elasticsearch JSON interface).
    9300 (Elasticsearch TCP transport -- cluster)
    5044 (Logstash Beats interface -- Beats).
    5000 removed (Logstash TCP interface) 
    sebp/elkx x is x-pack

    zookeeper EXPOSE 2181 2888 3888
    docker run --name zookeeper --restart always -d -p 2181:2181 zookeeper
    docker run --name zookeeper -d -p 2181:2181 zookeeper
    
    docker run -it --rm -p 9000:9000 -e ZK_HOSTS="localhost:2181" -e APPLICATION_SECRET=letmein sheepkiller/kafka-manager
    docker run -it --rm -p 9000:9000 -e APPLICATION_SECRET=letmein sheepkiller/kafka-manager
```