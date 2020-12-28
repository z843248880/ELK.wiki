# 配置：
## [root@a-p-maintenance-log-lgs01 ~]# egrep -v "^$|^#" /etc/logstash/logstash.yml   
node.name: logstash-110  
path.data: /var/lib/logstash  
pipeline.workers: 4  //与cpu核数相等  
pipeline.batch.size: 10000  
pipeline.batch.delay: 20  
config.reload.automatic: true  
config.reload.interval: 3s  
http.host: "0.0.0.0"  
http.port: 9600-9700  
path.logs: /var/log/logstash  
## [root@a-p-maintenance-log-lgs01 logstash]# egrep -v "^$|^#" /etc/logstash/pipelines.yml   
- pipeline.id: main  
  path.config: "/etc/logstash/conf.d/*.conf"  
# logstash索引名称差8小时问题
input   
{  
    file {  
        path => "/home/admin/logs/essc_auth/essc_auth.log"  
        start_position => "beginning"  
        codec => json  
    }}  

filter {  
  grok {  
       match => { "message" => "\[%{WORD:method}\] \[%{TIMESTAMP_ISO8601:timestamp}\] %{GREEDYDATA:syslog_message}"}  
        }  
   date {
       match => [ "timestamp", "yyyy-MM-dd HH:mm:ss" ]  
       target=>"@timestamp"  
       timezone=>"Asia/Shanghai"  
        }  

}  

output  
{  
       elasticsearch {  
                    hosts => ["172.29.21.114:9200"]  
                    index => "logstash-yun_p_essc_auth_edas-%{+YYYY.MM.dd}"  
            }  
}  
# logstash常用命令
/usr/share/logstash/bin/logstash -e 'input { stdin { } } output { stdout {} }'  
curl http://172.29.21.103:9200/_cat/indices?v  
/usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/redis-in.conf -t  
curl -XDELETE http://172.29.21.103:9200/logstash-noyun_p-nginx_8-json-nginxaccess-2020.05.07  
curl -XDELETE http://172.29.21.103:9200/logstash-*department*  
curl -XDELETE http://172.29.21.103:9200/* 或者 curl -XDELETE http://172.29.21.103:9200/_all ，删除全部  
