I'm going to record the slave status information in redis as this is pretty simple, and it can then be extracted with your language of choice (as it's a base64 encoded json structure)

I've built my own redis image, based off my CentOS 7.7 image. There's nothing special about it besides a couple settings provided in redis.conf (mem, mem policy, protected mode, etc). You can find that here: [kshenk/redis:latest](https://cloud.docker.com/repository/docker/kshenk/redis)

So let's plant the redis.yml compose file and bring that service up:
```
version: '3.1'

networks:
  net-generic:
    ipam:
      config:
        - subnet: 172.18.0.0/24

services:
  redis-00:
    image: kshenk/redis:latest
    networks:
      net-generic:
        aliases:
          - redis
    restart: always
    sysctls:
      net.core.somaxconn: 1024
```
```
docker-compose -f redis.yml up -d
```
_(Keep in mind this is not secured as this is all for demonstration purposes)_

a `docker ps` should show you something like the following:
```
CONTAINER ID        IMAGE                 COMMAND                  CREATED             STATUS              PORTS                 NAMES
faf2a33ccc04        kshenk/redis:latest   "/usr/local/bin/redi…"   2 days ago          Up About a minute   6379/tcp              stacks_redis-00_1
12992c81d28f        mysql:5.7.27          "docker-entrypoint.s…"   2 days ago          Up 14 seconds       3306/tcp, 33060/tcp   stacks_mysql-00_1
214743b7a103        mysql:5.7.27          "docker-entrypoint.s…"   2 days ago          Up 16 seconds       3306/tcp, 33060/tcp   stacks_mysql-01_1
599504ec7954        mysql:5.7.27          "docker-entrypoint.s…"   2 days ago          Up 14 seconds       3306/tcp, 33060/tcp   stacks_mysql-02_1
```
(Uptime/status is backwards here as I'm writing this spanning days)

## Next
[Light up the slave-check service](https://github.com/ksgh/dkrb-slave-check/wiki/Bring-in-the-slave-check-service)