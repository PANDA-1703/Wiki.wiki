Для начала сделаем манипуляции по защите ssh.

# Защита SSH
## Configuring SSH
```shell
ssh localhost
```

```shell
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.old
sudo nano /etc/ssh/sshd_config
```

<details>
<summary>sshd_config</summary>

```shell
Port 63555
Protocol 2
# Разрешённые пользователи
AllowUsers myuser
# Запрет входа в систему с правами root
PermitRootLogin no
# Отклонение пустых паролей
PermitEmptyPasswords no
# Установка тайм-аута сеанса
ClientAliveInterval 600
# Ограничение количества попыток аутентификации
MaxAuthTries 3
```
</details>

```shell
sudo systemctl restart sshd
```

Перезайти по ssh с новым портом.

## Fail2ban. Защита SSH от подбора пароля
[Guid](https://timeweb.cloud/docs/unix-guides/block-ssh-brute-force-attacks-fail2ban)
```shell
sudo apt install fail2ban
sudo systemctl enable fail2ban
```

Настройки Fail2ban хранятся в конфигурационном файле `/etc/fail2ban/jail.conf`.
```shell
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```

Пример настроек:
```shell
[DEFAULT]
ignoreip = 95.111.123.21
[sshd]  
enabled  = true  
findtime = 120  
maxretry = 3  
bantime = 43200
```

```shell
sudo systemctl restart fail2ban.service
```


## Установка сертификатов SSL
[Guid](https://serverspace.ru/support/help/lets-encrypt-ubuntu-20-04/)

**Для этого нам понадобится купленный домен.**

Откроем порты:
```shell
ufw allow 80
ufw allow 443
```

```shell
apt install python3-certbot-nginx
```

Команда для nginx:
```shell
sudo certbot --nginx --agree-tos --preferred-challenges http -d mydomain.ru
```

Смотрим, куда установились сертификаты.

Далее в GUI 3x-ui в панели настроек вставляем пути до сертификатов.
```shell
Public: /etc/letsencrypt/live/pandabambyk.ru/fullchain.pem
Private: /etc/letsencrypt/live/pandabambyk.ru/privkey.pem
```

Также, в консоли через main menu устанавливаем сертификаты: `18. SSL Certificates Management`.





