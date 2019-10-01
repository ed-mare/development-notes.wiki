- [Command Reference](https://redis.io/commands)
- [Clients for Languages](https://redis.io/clients)

## Tools 

- [Dockerfile (image) for debugging Redis](https://github.com/ed-mare/docker-debug/tree/master/redis)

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
# Sample Redis keys looking for big keys. GOOD!
redis-cli --bigkeys
```

### Ruby / Rails 

- [ActiveSupport::Cache::Store commands](https://api.rubyonrails.org/classes/ActiveSupport/Cache/Store.html)

```ruby
# Configure redis cache store in rails 

# (development.rb) redis_cache_store is new in 5.2
config.cache_store = :redis_cache_store, { 
   url: "redis://redis:6379/0",
   connect_timeout: 0.5,
   read_timeout: 0.5,
   write_timeout: 1,
   reconnect_attempts: 0
}

# Use rails cache interface (see link above)

def something_cached 
  Rails.cache.fetch(key, expires_in: 1.hour) do
    "something"     
  end
end 

# Or use redis client 

redis = Rails.cache.redis

redis.ping # => “PONG”
redis.set 'foo', 50
redis.get 'foo'
redis.exists 'foo'
redis.expire 'foo', 50
redis.del(‘foo’)
redis.ttl 'foo'
redis.keys # ['foo', 'bar', ...]
redis.keys 'fo*' # pattern match 
redis.memory(:usage, 'foo') # GOOD! => 2739 (bytes)
redis.debug(:object, 'foo') # GOOD! =>  "Value at:0x7fc4a82665d0 refcount:1 encoding:raw serializedlength:2665 lru:9274616 lru_seconds_idle:4486"

# Slow queries
redis.slowlog('get', 25)

# INFO
# https://scalegrid.io/blog/6-crucial-redis-monitoring-metrics/

redis.info 
redis.info["connected_clients"] 
redis.info["connected_slaves"]
redis.info["used_memory_human"] # GOOD! => "857.85K"
redis.info(:commandstats) # GOOD METRICS!

# Flush all data
redis.flushall
```