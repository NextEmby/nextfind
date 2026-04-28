**📖 官方Wiki** 
https://wiki.nextemby.com/nextfind
<br>
<br>

**🐳 一键部署**<br>
```
首次访问: http://你的服务器IP:8092
```
<br>

```
docker run -d \
  --name nextfind \
  --restart=unless-stopped \
  --network host \
  -e TZ=Asia/Shanghai \
  -e PORT=8092 \
  -v <配置文件存放路径>:/Config \
  nextemby/nextfind:latest
```
<br>

```
services:
  nextfind:
    image: nextemby/nextfind:latest
    container_name: nextfind
    restart: unless-stopped
    network_mode: host
    environment:
      - TZ=Asia/Shanghai
      - PORT=8092
    volumes:
      - <配置文件存放路径>:/Config
```
<br>
<br>
BUG反馈交流群https://t.me/NextEmbyChat
