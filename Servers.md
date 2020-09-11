# Nginx 

- Docs -> http://nginx.org/en/docs/
- Optimize -> [https://hostadvice.com/how-to/how-to-tune-and-optimize-performance-of-nginx-web-server/](https://hostadvice.com/how-to/how-to-tune-and-optimize-performance-of-nginx-web-server/)

## Tools

- Test compression http://www.whatsmyip.org/http-compression-test/
- OR...

```shell
# Run first to get size
curl http://example.com/ --silent --write-out "%{size_download}\n" --output /dev/null
# Run this to see if its compressed
curl http://example.com/ --silent -H "Accept-Encoding: gzip,deflate" --write-out "%{size_download}\n" --output /dev/null
```

## Commands

```shell
# version or with configs (-V) i.e., OpenSSL, modules
nginx -v
nginx -V

# list of processes
ps aux | grep nginx

# Changes made in the configuration file will not be applied until nginx is reloaded or restarted.
# (works in passenger docker container)
sudo nginx -s reload

# test config changes (works in passenger docker container)
sudo nginx -t

# get a dump of all configs 
sudo nginx -T

# get a dump of running instance config by finding process and then run, i.e. 
/usr/sbin/nginx -c /some/other/config -T
```
