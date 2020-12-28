# 配置：
## egrep -v "^$|^#" config/server.properties
broker.id=0  
num.network.threads=3  
num.io.threads=8  
socket.send.buffer.bytes=102400  
socket.receive.buffer.bytes=102400  
socket.request.max.bytes=104857600  
log.dirs=/data/services/kafka/kafka-logs-1  
num.partitions=40  
num.recovery.threads.per.data.dir=1  
offsets.topic.replication.factor=1  
transaction.state.log.replication.factor=1  
transaction.state.log.min.isr=1  
log.retention.hours=168  
log.segment.bytes=1073741824  
log.retention.check.interval.ms=300000  
zookeeper.connect=a-p-maintenance-kafka01.devops.ppp:2181,a-p-maintenance-kafka02.devops.ppp:2181,a-p-maintenance-kafka03.devops.ppp:2181  
zookeeper.connection.timeout.ms=18000  
group.initial.rebalance.delay.ms=0  

# 常用命令：
/data/services/kafka/kafka_use/bin/kafka-consumer-groups.sh --describe --group kafka-noyun-p-nginx --bootstrap-server localhost:9092 | grep logstash110-0 | awk '{print "topic="$2,"lagnumber="$6}'  
/data/services/kafka/kafka_use/bin/kafka-consumer-groups.sh --describe --group kafka-noyun-p-nginx --bootstrap-server localhost:9092   
/data/services/kafka/kafka_use/bin/kafka-consumer-groups.sh --list--bootstrap-server localhost:9092   
/data/services/kafka/kafka_use/bin/kafka-topics.sh --alter --zookeeper a-p-maintenance-kafka01.devops.ppp:2181 --topic noyun-pi-nginx --partitions 8  
/data/services/kafka/kafka_use/bin/kafka-topics.sh --bootstrap-server a-p-maintenance-kafka01.devops.ppp:9092 --describe --topic noyun-p-nginx  
