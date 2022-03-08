Setting up manual testing scenarios involving proxies can be surprisingly difficult. This page contains some recommended tools and configurations to help make this easier.

## HTTP/HTTPS Proxy

### Setting up
Setting up an HTTP proxy can most easily be done via Squid. Squid can be installed via:
```
sudo apt-get install squid
```

If you wish to user password authentication for your proxy, create a file to store the password
```
sudo touch /etc/squid/passwords
```
Then you will need to add a user/password for auth. We can do this with `htpasswd`.
```
sudo apt-get install apache2-utils
sudo htpasswd /etc/squid/passwords <username>
```
The system will then prompt you to enter a new password for this user.

You will now need to edit the configuration file located at `/etc/squid/squid.conf`

### Recommended squid.conf file (using authentication)
```
auth_param basic program /usr/lib/squid3/basic_ncsa_auth /etc/squid/passwords
auth_param basic realm Squid proxy-caching web server
auth_param basic credentialsttl 2 hours
acl authenticated proxy_auth REQUIRED
http_access allow authenticated
http_access deny all
http_port 3128
```
### Recommended squid.conf file (no auth)
```
http_access allow all
http_port 3128
```


### Testing
Now simply start the proxy up
```
sudo service squid start
```

We can verify that it is running by trying to access the internet with `curl`. These commands should return your IP

Use this one if using proxy authentication:
```
curl --proxy http://127.0.0.1:3128 --proxy-user <username> https://www.httpbin.org/ip
```
Or this one if there is no proxy authentication:
```
curl --proxy http://127.0.0.1:3128 https://www.httpbin.org/ip
```

When you are done, you can stop the proxy server with
```
sudo service squid stop
```

## SOCKS4 Proxy

## SOCKS 5 Proxy