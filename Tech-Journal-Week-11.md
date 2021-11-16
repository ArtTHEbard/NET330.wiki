## Configuring Load Balancing in HAProxy

### Define the "Frontend"
* edit /etc/haproxy/haproxy.cfg
  * Under "#define frontend" we will need to enter the following:
```
frontend web-srv-pool-1  (this creates a VIP for a server pool call web-srv-pool-1
bind *:80   (this says that the pool will use the HAProxy server's IP address and port 80)
default_backend web_servers  (the backend servers group is called "web_servers")
```
### Define the Backend
* Under the "# define backend" section in haproxy.cfg, enter the following
```
backend web_servers (creates a backend group called "web_servers")
balance roundrobin  (use the roundrobin method for load balancing)
server server1 ip_of_server1:80
server server2 ip_of_server2:80
```
* Save your haproxy.cfg file
* restart haproxy service
* Use systemctl status haproxy to make sure haproxy is "active"
### Testing HAProxy
* From your workstation - browse to the HAProxy IP address
* You should see either the Server1 or Server2 web page
* Refresh - use different browsers etc. and you should see it switch between Server1 and Server2!


## Enable HAProxy Logging

### Configure rsyslog config file /etc/rsyslog.conf  
* Uncomment line 15&16, add line 17
  * $AllowedSender UDP, 127.0.0.1
* Edit line 54
  * *.info;mainl.none;authpriv.none....;local2.none.
  * local2.*   /var/log/haproxy.log
* Make sure to do the last part - and restart rsyslog
### Restart HAproxy

* do a "tail -f /var/log/haproxy.log" and make connections from your workstation browser to your "frontend".  The connections should be logged

## Configure Health Checks

### Enable Health Checks for the Backend Servers
* Edit the haproxy.cfg file
 * In the "backend" section add "check" after the server definitions
```
e.g. 
server             www01 10.0.0.31:80 check
```
* Save the file and restart haproxy

### Test Health Check for Down Servers

* Run a tail -f /var/log/haproxy.log
* shutdown Server2
* Wait for a bit and monitor the log
  * You should see a "server2 is Down" message
* Try and connect to the Frontend IP - you should only get Server1 responses
* Restart Server2 (don't forget dhclient and to restart httpd)
  * You should see "server 2 is Up" message

## Additional HAProxy Configurations

* change the web server Apache listening ports on server1 and server2 from 80 to 8008
* Update HAproxy for the changed ports
  * Frontend connection should still be port 80
* Update the firewall on the web server(s) to allow port 8008 (firewall-cmd command)

* Update the HTTP Checks to look for specific URL
  * Edit haproxy.cfg
  * Under the "backend web_servers" configuration: 
```
option httpchk HEAD /index.html HTTP/1.1\r\nHost:192.168.3.148
```

* Restart HAProxy
* tail -f /var/log/haproxy.log
* rename /var/www/html/index.html on server 1 or server 2
  * You should see a Layer 7 Down message in HAProxy
* change back to index.html and HAProxy should mark server as UP