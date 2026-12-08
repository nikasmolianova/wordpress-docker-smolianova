# WordPress у Docker Compose (Ubuntu)

Стек: MySQL 8.0, WordPress (php-fpm), Nginx з самопідписним SSL.

## Запуск
1. Додати `127.0.0.1 nika-smolianova.local` у /etc/hosts
2. Створити `.env` (MYSQL_DATABASE, MYSQL_ROOT_PASSWORD, MYSQL_USER, MYSQL_PASSWORD)
3. Згенерувати сертифікат у `nginx-conf`:
   openssl genrsa -out nika-smolianova.key 2048
   openssl req -new -x509 -key nika-smolianova.key -out nika-smolianova.crt -days 365 -subj "/CN=nika-smolianova.local"
4. `docker compose up -d`
