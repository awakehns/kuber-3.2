# Домашнее задание к занятию `«Установка Kubernetes»` - `Демин Герман`

### Задание 1

Подготовлю 5 нод, используя виртуальные машины на базе qemu/libvirt, скачав образ облачного debian и поменяв в нем пароль от рута чтобы предварительно зайти и настроить ssh,
внесу туда некоторые настройки с помощью ansible, чтобы подготовить ноды для kubernetes.

```
sudo qemu-nbd --connect=/dev/nbd0 debian-12-nocloud-amd64-20260316-2418.qcow2   

sudo mount /dev/nbd0p1 /mnt

sudo chroot /mnt/

passwd

qemu-img create -f qcow2 \
  -b debian-12-nocloud-amd64-20260316-2418.qcow2 \
  -F qcow2 \
  master.qcow2

qemu-system-x86_64 \
  -enable-kvm \
  -m 1024 \
  -smp 2 \
  -cpu host \
  -hda master.qcow2 \
  -nic user,hostfwd=tcp::2222-:22
```

Устанавливаю ssh и разрешаю вход под рутом для проверки, после раскопирую образ диска на worker1-4 с уже преднастроенным ssh по руту.

```
for i in 1 2 3 4; do 
  cp master.qcow2 worker${i}.qcow2
done
```

Проверяю, что доступ по ssh есть.

```
nohup qemu-system-x86_64 \
  -enable-kvm \
  -m 1024 \
  -smp 2 \
  -cpu host \
  -hda worker1.qcow2 \
  -nic user,hostfwd=tcp::2222-:22
  
ssh -i ~/Work/Demin/kuber/kuber-3.2/ansible/ssh root@127.0.0.1 -p 2222
Linux master 6.1.0-44-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.164-1 (2026-03-09) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Fri Mar 27 06:42:20 2026 from 10.0.2.2
root@master:~# 
```

Делаю сервисы для всех виртуалок чтобы висели в фоне в доступе

Пример для мастера

[qemu-master.service](qemu-master.service)

Различаться будут только порты ssh, имена, количество оперативной памяти. Раскидываю сервисы в /etc/systemd/system и запускаю. Теперь есть 5 виртуалок с доступом по ssh. Перехожу к ansible


`mkdir ansible`

`cd ansible`

`ssh-keygen -t ed25519 -N "" -f ssh`

```
for p in 2222 2223 2224 2225 2226; do
  sshpass -p 000000 ssh-copy-id -i ssh.pub \
    -o StrictHostKeyChecking=no \
    -p $p root@127.0.0.1
done
```

`nano inventory.ini`

[/ansible/invintory.ini](/ansible/inventory.ini)

`nano playbook.yml`

[/ansible/playbook.yml](/ansible/playbook.yml)

`ansible-playbook -i inventory.ini playbook.yml`

Тут я столкнулся с проблемой, что кубер не заводится на nat виртуалках, ноды просто друг друга не видят, что кажется очевидным, но изначально я об этом не подумал. Настраиваю выделенную сеть для виртуалок чтобы функционировал кубер. Заодно подниму маленький dhcp для виртуалок, чтобы не настраивать сеть на каждом вручную.

```
sudo nmcli connection add type bridge ifname br-k8s con-name br-k8s

sudo nmcli connection modify br-k8s ipv4.method manual ipv4.addresses 10.0.0.1/24 ipv4.never-default yes ipv6.method ignore connection.autoconnect yes

sudo nmcli connection up br-k8s

sudo ip link set br-k8s promisc on
```

Далее по одному tap интерфейсу для каждой виртуалки. Для примера виртуалка master

```
sudo nmcli connection add type bridge-slave ifname tap-master master br-k8s connection.autoconnect yes

sudo nmcli connection modify tap-master bridge-slave.bridge br-k8s

sudo nmcli connection modify tap-master connection.autoconnect yes
```

Привязываю к интерфейсу моста

`sudo ip link set tap-master master br-k8s`

Делаю dhcp

```
sudo pacman -S dhcp

sudo nano /etc/dhcpd.conf
```

[dhcpd.conf](dhcpd.conf)

`sudo systemctl enable --now dhcpd4.service`

И соответственно меняю сервисы виртулок

`sudo nano /etc/systemd/system/qemu-master.service`

Добавляю

```
  -netdev tap,id=hn0,ifname=tap-master,script=no,downscript=no,vhost=on \
  -device virtio-net-pci,netdev=hn0,mac=52:54:00:12:34:50
```

mac будет отличаться на одну последнюю цифру у каждой виртуалки

Строчку с нат оставляю для удобства подключения по ssh. 
Добавляю права на мост для qemu

`sudo echo "allow br-k8s" | sudo tee /etc/qemu/bridge.conf  `

Переподнимаю виртуалки, поднимаю сетевые интерфейсы

```
sudo systemctl daemon-reload

sudo systemctl restart qemu-master qemu-worker*
```

Теперь можно запускать плейбук

`ansible-playbook -i inventory.ini playbook.yml`

![playbook](/img/playbook.png)

Кластер должен быть уже готов. Проверяю

![nodes](/img/nodes.png)

Стоит упомянуть, что моей целью была некоторая степень автоматизации помимо простого выполнения задания. На данный момент можно поднять сколько угодно виртуалок, используя этот же шаблон действий и тот же самый плейбук ansible, и все они появятся в итоге в кластере кубера. Я бы мог добиться большей автоматизации, если бы использовал например proxmox, но все же решил ограничиться qemu, чтобы слишком сильно не переусложнять и так усложненную мной задачу.
