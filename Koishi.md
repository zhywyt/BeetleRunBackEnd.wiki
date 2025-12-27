There is how to use [koishi](https://koishi.chat/zh-CN/) as the middle layer of your QQ robot.

docker-compose.yml  
```
services:  
  koishi:  
    image: koishijs/koishi:latest  
    container_name: koishi  
    ports:  
      - "5140:5140"  
    volumes:  
      - /opt/koishi:/koishi  
    environment:  
      - TZ=Asia/Shanghai  
    restart: always  
    network_mode: bridge  
    extra_hosts:  
      - host.docker.internal:host-gateway  
```