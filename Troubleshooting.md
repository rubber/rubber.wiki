**Monit**
* Role : monit
* Type : Binary
* Started By : init
* Home : /usr/bin
* Config : /etc/monit
* Log : /var/log/monit.log

**Elastic Search**
* Role : elasticsearch
* Type : Binary
* Started By : Monit
* Home : /usr/local/elasticsearch-0.19.12
* Config : /usr/local/elasticsearch-0.19.12/config
* Log : /var/log/upstart/elasticsearch.log

**Graylog Server**
* Role : graylog_server
* Type : Binary
* Started By : Monit
* Home : /usr/local/graylog2-server-0.9.6p1
* Config : /mnt/[appname]-[server]/releases/[release]/config/rubber/role/graylog_server/
* Log : /var/log/monit.log

**Graylog Web Interface**
* Role : graylog_web
* Type : Rails Application
* Started By : Graylog Server
* Home : /usr/local/graylog2-web-interface-0.9.6p1
* Config : /usr/local/graylog2-web-interface-0.9.6p1/config
* Log : /usr/local/graylog2-web-interface-0.9.6p1/log, /var/log/upstart/graylog-web.log

**Graphite**
* Role : graphite_server
* Type : Python/Django Application 
* Started By : Monit
* Home : /opt/graphite/webapp
* Config : /etc/collectd/conf.d/graphite.conf, /opt/graphite/conf
* Log : /var/log/upstart/graphite-server.log, /var/log/upstart/graphite-web.log

**Haproxy**
* Role : haproxy
* Type : Binary
* Started By : Monit
* Home : /usr/sbin
* Config : /etc/haproxy
* Log : /var/log/haproxy.log