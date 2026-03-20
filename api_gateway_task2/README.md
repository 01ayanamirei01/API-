# API Gateway на Nginx

## Что делает конфигурация
- проксирует `/api/v1/users` -> `http://<USER_SERVICE_IP>:5001/users`
- проксирует `/api/v1/posts` -> `http://<POST_SERVICE_IP>:5002/posts`
- передает стандартные заголовки `Host`, `X-Forwarded-For`, `X-Real-IP`, `X-Forwarded-Proto`
- пишет gateway access log в отдельный файл `/var/log/nginx/api_gateway_access.log`

## Где заменить IP
В файле `api_gateway.conf` поменяйте:
- `192.168.1.101:5001` на реальный адрес User Service
- `192.168.1.102:5002` на реальный адрес Post Service

## Установка на отдельную VM (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install -y nginx
sudo cp api_gateway.conf /etc/nginx/sites-available/api_gateway.conf
sudo ln -sf /etc/nginx/sites-available/api_gateway.conf /etc/nginx/sites-enabled/api_gateway.conf
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

## Проверка
```bash
curl http://<Nginx_IP>/health
curl http://<Nginx_IP>/api/v1/users
curl http://<Nginx_IP>/api/v1/posts
curl http://<Nginx_IP>/api/v1/posts/1
curl http://<Nginx_IP>/api/v1/users/1
```

## Проверка логов
```bash
sudo tail -f /var/log/nginx/api_gateway_access.log
sudo tail -f /var/log/nginx/api_gateway_error.log
```

## Вариант в контейнере
```bash
docker build -t api-gateway-nginx .
docker run -d --name api-gateway -p 80:80 api-gateway-nginx
```

## Как эмулировать firewall
### На клиентской машине
Добавьте правила, блокирующие прямой доступ к портам backend:
```bash
sudo iptables -A OUTPUT -p tcp -d <USER_SERVICE_IP> --dport 5001 -j REJECT
sudo iptables -A OUTPUT -p tcp -d <POST_SERVICE_IP> --dport 5002 -j REJECT
```

### Или на серверах backend
Разрешите порт 5001/5002 только от IP gateway, а от client запретите.

Пример с UFW:
```bash
sudo ufw allow from <NGINX_GATEWAY_IP> to any port 5001 proto tcp
sudo ufw deny 5001/tcp

sudo ufw allow from <NGINX_GATEWAY_IP> to any port 5002 proto tcp
sudo ufw deny 5002/tcp
```
