- [Command Reference](https://redis.io/commands)
- [Clients for Languages](https://redis.io/clients)

## Redis-cli

- [Usage](https://redis.io/topics/rediscli)

### Docker 

Images are available at [https://hub.docker.com/_/redis](https://hub.docker.com/_/redis). 
Add to development docker-compose.yml:

```yml 
redis:
     image: 'redis:5.0.4-alpine'
     command: redis-server
```
Connect to it:

```shell
docker-compose exec redis /bin/sh 
redis-cli 
get 'foo'
```

### Commands

```shell
# Sample Redis keys looking for big keys.
redis-cli --bigkeys
```