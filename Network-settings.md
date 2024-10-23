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

#  Mounting disks
Show our disks:
```shell
lsblk
```
From NTFS to ext4:
```shell
sudo umount /dev/sda1
sudo umount /dev/sdc2
sudo mkfs.ext4 /dev/sda1
sudo mkfs.ext4 /dev/sdc2
```
Next, we will identify the UUID of the disk:
```shell
sudo blkid
```
We'll see something like this:
```shell
/dev/sdb2: UUID="0c3b51cf-e679-XXXX-XXXX-a9707c3ff9ad" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="d2edcecd-XXX-XXX-969c-81c84cfa206f"
/dev/sdb3: UUID="3c237b1a-5d7d-XXXX-XXXX-e08b3e88d525" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="2d3dd40b-XXXX-XXXX-a7ae-9d6adf853f20"
/dev/sdc2: UUID="accf1ee9-8f08-XXXX-XXXX-2e2870543e7e" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="b8XXXXe-02"
/dev/sdc1: UUID="01E8-D8D9" BLOCK_SIZE="512" TYPE="vfat" PARTUUID="b8f3c5ce-01"
/dev/sda1: UUID="c61a6b31-c6f2-XXXX-XXXX-ee9e6c982088" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="03XXX9-01"
/dev/loop1: TYPE="squashfs"
...
/dev/loop5: TYPE="squashfs"
/dev/loop3: TYPE="squashfs"
/dev/sdb1: PARTUUID="2c34789a-6340-4ccd-XXXX-7203713b21f3"
```
Let's mount our disks:
```shell
sudo mount UUID=c61a6b31-XXXX-XXXX-XXXX-ee9e6c982088 /mnt/hdd1
sudo mount UUID=accf1ee9-8f08-XXXX-XXXX-2e2870543e7e /mnt/hdd2
```
And check it:
```shell
df -h /mnt/hdd1
df -h /mnt/hdd2
```
In order for the partitions to be mounted automatically when the system boots, they must be added to the ***/etc/fstab***:
```shell
UUID=c61a6b31-c6f2-4ba2-8b5c-ee9e6c982088 /mnt/hdd1 ext4 defaults 0 0
UUID=accf1ee9-8f08-4690-9ecd-2e2870543e7e /mnt/hdd2 ext4 defaults 0 0
```

# Samba
[Guide](https://losst.pro/nastrojka-samba-v-ubuntu-15-10)

**Windows 10/11:**

Open the cmd (Administrator):

`notepad C:\Windows\System32\drivers\etc\hosts`

Add in the file:

`192.168.0.1 server.domain.com server`

**Ubuntu-server. Samba.**

Install:
```shell
sudo apt update && sudo apt upgrade
sudo apt install samba
```
Copy old config:

```shell
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.old
```

Edit ***smb.conf***:
```shell
sudo nano /etc/samba/smb.conf
```
```shell
[global]
workgroup = WORKGROUP
server string = %h server (Samba, Ubuntu)
netbios name = Ubuntu Share
dns proxy = no
log file = /var/log/samba/log.%m
max log size = 1000
passdb backend = tdbsam
unix password sync = yes
passwd program = /usr/bin/passwd %u
pam password change = yes
map to guest = bad user
usershare allow guests = yes
#=============================
[hdd1]
path = /samba/hdd1
browsable = yes
writable = yes
guest ok = yes
read only = no
```
```shell
sudo service smdb restart
```
In ***Windows***, in the file manager we write ```\\192.168.0.XX```

```\\192.168.0.XX\hdd1```