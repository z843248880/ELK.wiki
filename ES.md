# 配置：
## [root@a-p-maintenance-log-es01 ~]# egrep -v "^$|^#" /etc/elasticsearch/elasticsearch.yml
cluster.name: p-prod  
node.name: p-prod-data-21-103  
node.data: true   //纯data节点  
node.master: false  
cluster.max_shards_per_node: 100000   //默认每个节点上100个分片，防止分片数量大于默认值而无法分配；尤其用于日志存储的es，至少每天一个索引，一个索引可能就几个、   
                                      //几十个分片。  
path.data: /data/services/elasticsearch/data  //挂载2T磁盘到/data  
path.logs: /data/services/elasticsearch/log  
network.host: 172.29.21.103  
discovery.seed_hosts: ["172.29.21.103", "172.29.21.104","172.29.21.105","172.29.21.106","172.29.21.107","172.29.21.122","172.29.21.123","172.29.21.198", "172.29.21.199", "172.29.21.200"]  
cluster.initial_master_nodes: ["172.29.21.198", "172.29.21.199", "172.29.21.200"]  

## [root@a-p-maintenance-log-es01 ~]# egrep -v "^$|^#" /etc/elasticsearch/jvm.options 
-Xms32g //过大的jvm堆内存设置会降低性能，而且堆内存越大，fullgc耗时越久，fullgc期间应用会暂停一切工作，过长的gc耗时会让其他节点认为该节点已死，将其剔除。  
-Xmx32g  
8-13:-XX:+UseConcMarkSweepGC  
8-13:-XX:CMSInitiatingOccupancyFraction=75  
8-13:-XX:+UseCMSInitiatingOccupancyOnly  
14-:-XX:+UseG1GC  
14-:-XX:G1ReservePercent=25  
14-:-XX:InitiatingHeapOccupancyPercent=30  
-Djava.io.tmpdir=${ES_TMPDIR}  
-XX:+HeapDumpOnOutOfMemoryError  
-XX:HeapDumpPath=/data/services/elasticsearch/log/heapdump  
-XX:ErrorFile=/data/services/elasticsearch/log/hs_err_pid%p.log  
8:-XX:+PrintGCDetails  
8:-XX:+PrintGCDateStamps  
8:-XX:+PrintTenuringDistribution  
8:-XX:+PrintGCApplicationStoppedTime  
8:-Xloggc:/data/services/elasticsearch/log/gc.log  
8:-XX:+UseGCLogFileRotation  
8:-XX:NumberOfGCLogFiles=32  
8:-XX:GCLogFileSize=64m  
9-:-Xlog:gc*,gc+age=trace,safepoint:file=/data/services/elasticsearch/log/gc.log:utctime,pid,tags:filecount=32,filesize=64m  


# 优化点：
## es默认就做了比较合适的调优，所以可调优的点不是很多，比较有效的调优点见下：
1. 升级硬件配置，cpu 内存 磁盘
1. 关闭副本分片，默认是1个。
1. 调大refresh_interval。默认是1s，此参数的效果是存入es的数据1秒后就可以在es里搜索到。
1. translog改为异步，调大异步刷新时间。默认是实时，即每一条入es的数据，都会从内存刷新到磁盘。改为异步后，达到刷新时间了才会把数据从内存刷到磁盘。
1. 修改主分片数量为es data node数量，es默认会保证主分片分布到不同的data node上，所以可以实现充分利用各data node的磁盘。但主分片数量并不是越多越好。
## 下面是针对logstash的index template做的优化：
{  
    "order" : 0,  
    "index_patterns" : [  
      "logstash-*"    //作用于所有以"logstash-"开头的index  
    ],  
    "settings" : {  
      "index" : {  
        "number_of_shards" : "15",  //主分片数量与es data node数量一样。  
        "number_of_replicas" : "1", //副本分片设置为1个，默认也是1个。当es出现性能问题时，可在线将此值改为0个，效果比较明显。但是没有副本分片，也就缺少分片高可   
                                    //用了。  
        "refresh_interval" : "60s"， //刷新时间。  
      },  
      "translog": {  
        "sync_interval":"60s",       //多久刷一次。  
        "durability":"async"         //异步把数据从内存刷到磁盘  
      }  
    },  
    "mappings" : {  
      "dynamic_templates" : [   //动态索引，logstash把数据存入es后，利用此动态索引模板创建索引。如果没有这个，数据也能存入es，但是没法按key来过滤内容了，因为对   
                                //所有key都没有索引。  
        {  
          "message_field" : {  
            "path_match" : "message",  
            "mapping" : {  
              "norms" : false,  
              "type" : "text"  
            },  
            "match_mapping_type" : "string"  
          }  
        },  
        {  
          "string_fields" : {  
            "mapping" : {  
              "norms" : false,  
              "type" : "text",  
              "fields" : {  
                "keyword" : {  
                  "ignore_above" : 256,  
                  "type" : "keyword"  
                }  
              }  
            },  
            "match_mapping_type" : "string",  
            "match" : "*"  
          }  
        }  
      ],  
      "properties" : {  
        "@timestamp" : {  
          "type" : "date"   //用于日期索引，必有。如果去掉，那么logstash传入es的数据将没有时间戳，不能按时间查了，按最近时间显示的日志也是空。  
        },  
        "geoip" : {  
          "dynamic" : true,  
          "properties" : {  
            "ip" : {  
              "type" : "ip"  
            },  
            "latitude" : {  
              "type" : "half_float"  
            },  
            "location" : {  
              "type" : "geo_point"  
            },  
            "longitude" : {  
              "type" : "half_float"  
            }  
          }  
        },  
        "@version" : {  
          "type" : "keyword"  
        }  
      }  
    }  
}  