# Static IP

```shell
sudo cp /etc/netplan/00-installer-config.yml /etc/netplan/00-installer-config.yml.old
sudo nano /etc/netplan/00-installer-config.yml
```
Change to:
```shell
network:
  version: 2
  renderer: networkd
  ethernets:
    enp2s0:
      addresses:
        - 192.168.0.50/24
      routes:
        - to: 0.0.0.0/0
          via: 192.168.0.1
          on-link: true
      nameservers:
        addresses: [192.168.0.1, 1.1.1.1]

```
Apply setting:
```shell
sudo netplan apply
```

# Configuring SSH

```shell
ssh localhost
```
Copy the default configuration:
```shell
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.old
```
```shell
sudo nano /etc/ssh/sshd_config
```
<details>
<summary>sshd_config</summary>

```shell
Port 1234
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
or
```shell
sudo service sshd reload
```
