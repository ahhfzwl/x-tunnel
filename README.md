若CF域名SSL为灵活则服务器执行：
```
x-tunnel -l ws://:30000/x-tunnel
```
若CF域名SSL为完全则服务器执行：
```
x-tunnel -l wss://:30000/x-tunnel
```
非标端口CF回源规则要重写端口。

客户端命令：
```
x-tunnel -l socks5://:30000,http://:30001 -f wss://x-tunnel.net/x -ip 162.159.38.255
```
测试延迟：
```
curl -x socks5h://127.0.0.1:30000 speed.cloudflare.com/cdn-cgi/trace -w "%{time_total}\n"
curl -x socks5h://127.0.0.1:30000 -s http://www.google.com/generate_204 -w "%{time_total}\n"
time seq 1 20 | xargs -n1 -P20 -I{} curl -x 127.0.0.1:30001 http://www.google.com/generate_204 -w '%{time_total}\n'
```
