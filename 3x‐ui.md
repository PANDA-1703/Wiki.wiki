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
reboot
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

## Установка 3x-ui
[Guid](https://github.com/MHSanaei/3x-ui)

### Install & Upgrade


```shell
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

### Docker
Install Docker:
```shell
bash <(curl -sSL https://get.docker.com)
```

Clone repository:
```shell
git clone https://github.com/MHSanaei/3x-ui.git
cd 3x-ui
```

Start service:
```shell
docker compose up -d
```

Add `--pull always` flag to make docker automatically recreate container if a newer image is pulled. See https://docs.docker.com/reference/cli/docker/container/run/#pull for more info.

OR

```shell
docker run -itd \
   -e XRAY_VMESS_AEAD_FORCED=false \
   -v $PWD/db/:/etc/x-ui/ \
   -v $PWD/cert/:/root/cert/ \
   --network=host \
   --restart=unless-stopped \
   --name 3x-ui \
   ghcr.io/mhsanaei/3x-ui:latest
```

Update to the Latest Version:
```shell
cd 3x-ui
docker compose down
docker compose pull 3x-ui
docker compose up -d
```

Remove 3x-ui from Docker:
```shell
docker stop 3x-ui
docker rm 3x-ui
cd --
rm -r 3x-ui
```

## Установка сертификатов SSL (через WEBNAMES)
[Guide](https://github.com/regtime-ltd/certbot-dns-webnames)

**Для этого нам понадобится купленный домен (например, mydomain.ru).**

Откроем порты:
```shell
ufw allow 80
ufw allow 443
```

```shell
sudo apt-get install certbot 

mkdir letsencrypt_certbot

cd letsencrypt_certbot && git clone https://github.com/certbot/certbot && git clone https://github.com/regtime-ltd/certbot-dns-webnames

curl -k "https://www.webnames.ru/scripts/json_domain_zone_manager.pl?action=get_config_certbot&domain=mydomain.ru&apikey=*44CFF..*your_api_key*..F7D9E" -o certbot-dns-webnames/config.sh
```

```shell
sudo letsencrypt certonly \
  --manual-public-ip-logging-ok \
  --agree-tos \
  --email admin@mydomain.ru \
  --renew-by-default \
  -d mydomain.ru \
  -d "*.mydomain.ru" \
  --manual \
  --manual-auth-hook /home/panda/letsencrypt_certbot/certbot-dns-webnames/authenticator.sh \
  --manual-cleanup-hook /home/panda/letsencrypt_certbot/certbot-dns-webnames/cleanup.sh \
  --preferred-challenges dns-01 \
  --server https://acme-v02.api.letsencrypt.org/directory
```

** _Все операции нужно производить с правами root._

** _Cкрипт останавливается на 10 минут для добавления записей на DNS-серверы._

Смотрим, куда установились сертификаты.

Далее в GUI 3x-ui в панели настроек вставляем пути до сертификатов.
```shell
Public: /etc/letsencrypt/live/mydomain.ru/fullchain.pem
Private: /etc/letsencrypt/live/mydomain.ru/privkey.pem
```

Также, в консоли через main menu устанавливаем сертификаты: `18. SSL Certificates Management`.





