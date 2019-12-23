Tested on CentOS 7 VM with ~4CPU 8GB RAM  
e.g.  
Linode 8GB  
4 CPU, 160GB Storage, 8GB RAM  
 
----  
 
[boot VM]  
 
yum install docker  
 
#enable start on boot  
systemctl enable docker  
#later, if needed to start docker:  
#systemctl start docker  
  
#replace [x] with latest number in hub.docker.com repository:  
docker pull floodspark/elk:v[x]  
 
docker network create -d bridge backend  
 
#needed by elastic  
nano /etc/sysctl.conf  
 
add: vm.max_map_count=262144  
 
[save change]  
 
sysctl -p  
 
#This takes a while to boot and may cause errors with subsequent p0f and/or filebeat boots due to inability to connect to ports  
#replace [x] with latest number in hub.docker.com repository:  
docker run -e ES_CONNECT_RETRY=300 -d --name elk --network=backend floodspark/elk:v[x]  
 
#replace [x] with latest number in hub.docker.com repository:  
docker pull floodspark/p0f:v[x]  
 
mkdir /var/tmp/p0f  
 
#replace [x] with latest number in hub.docker.com repository and -i flag value with your listening interface's name  
docker run --network=host --name p0f -u root -v /var/tmp/p0f:/tmp/p0f:z -d floodspark/p0f:v[x] /opt/p0f/p0f -i [interface here] -o /tmp/p0f/p0f.log  
 
#replace [x] with latest number in hub.docker.com repository:   
docker pull floodspark/filebeat:v[x]  
 
#replace [x] with latest number in hub.docker.com repository:  
docker run -d --name=filebeat --network=backend -v /var/tmp/p0f:/tmp/p0f/ floodspark/filebeat:v[x] filebeat  

#replace [x] with latest number in hub.docker.com repository:  
docker pull floodspark/resty:v[x]  
#running below may fail if elk (upstream) container is not running  
#replace [x] with latest number in hub.docker.com repository:  
docker run -d --name resty --network=backend -p 80:80 -p 443:443 floodspark/resty:v[x]  

#replace [x] with latest number in hub.docker.com repository:  
docker pull floodspark/redis:v[x]  

#elk password setup. Use qE*7Pj43Or for default password.  
/opt/elasticsearch/bin/elasticsearch-setup-passwords interactive

#create logstash_internal user via web UI with default password of qE*7Pj43Or, logging in as elastic user:  
follow this: https://www.elastic.co/guide/en/logstash/current/ls-security.html#ls-http-auth-basic

#replace [x] with latest number in hub.docker.com repository:  
docker run -d --name redis --network=backend floodspark/redis:v[x]

---

#Optional, to import the demo dashboard:  
go to http://localhost/app/infra#/logs?_g=()  
click Change source configuration  
set Logindices to *  
Click Update Source  
Go to /app/kibana#/management/kibana/objects?_g=()  
Import the JSON file from https://github.com/GSMcNamara/Floodspark/blob/master/demo/export.ndjson  

#TODO: optional, to create dashboard-only user (only view permission)  
  
#to proxy your real website, change the following line in /etc/nginx/conf.d/default.conf of the resty docker container:  
proxy_pass http://elk:5601/;  
#and this line to your domain:  
proxy_set_header Host [your domain here];  
#then issue the following to reload the config:  
nginx -s reload

----  

--- helpful commands ---
 
#check status of all containers  
docker ps -a  
 
#debug a container  
docker exec -it [container name] /bin/bash  
 
#get command used to start container  
docker inspect -f "{{.Name}} {{.Config.Cmd}}" $(docker ps -a -q)  

#list all images  
docker images  

#archive elastic data  
docker run --rm --volumes-from elk -v $(pwd):/backup ubuntu tar cvf /backup/backup.tar /var/lib/elasticsearch

#unpack into volume  
docker run --rm --volumes-from elk -v $(pwd):/backup ubuntu bash -c "cd /var/lib/elasticsearch && tar xvf /backup/backup.tar --strip 1"

#run the redis-cli  
docker run -it --network backend --rm redis redis-cli -h redis  
#list all existing ip addresses in blacklist:  
KEYS *  
#delete all ip addresses from blacklist:  
FLUSHALL