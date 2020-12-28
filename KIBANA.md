# 配置：
## [root@a-p-maintenance-log-kib01 ~]# egrep -v "^$|^#" /etc/kibana/kibana.yml   
server.host: "172.29.21.116"  
elasticsearch.hosts: ["http://172.29.21.201:9200"]  
elasticsearch.requestTimeout: 180000  
i18n.locale: "en"  