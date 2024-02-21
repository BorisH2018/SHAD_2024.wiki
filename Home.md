# Инструкции для лабораторных работ по сетевому курсу ШАД 
## Базовые настройки окружения
Топология для лабораторных заданий 1 и 2 следующая:

![image](https://github.com/BorisH2018/SHAD_2024/assets/40805248/ca465016-0c5a-4323-8f8e-a8a7dfe31522)
Перед выполнением лабораторных заданий необходимо подготовить базовый сетап на своем ноутбуке, согласно предлагаемой топологии.

Для эмуляции виртуальных маршрутизаторов и клиентских компьютеров предлагается использовать Docker контейнеры. Docker можно ставить как под Linux, так и под Windows, но в последнем случае необходим WSL.

Само сетевое окружение создается при помощи [containerlab](https://containerlab.dev/quickstart/).

Виртуальные маршрутизатор и РС во всех лабораторных работах - это [FRR](https://docs.frrouting.org/en/latest/overview.html).

Процедура инсталляции для Ubuntu (аналогично Windows + WSL):
1. Инсталляция containerlab

```bash
echo "deb [trusted=yes] https://apt.fury.io/netdevops/ /" | sudo tee -a /etc/apt/sources.list.d/netdevops.list
sudo apt update && sudo apt install containerlab
```

2. Инсталляция Docker engine под WSL

Докер можно установить [по инструкции с офциального сайта](https://docs.docker.com/get-docker/). 
Ниже коротко описано то же самое. 

```bash
curl -L https://gist.githubusercontent.com/hellt/e8095c1719a3ea0051165ff282d2b62a/raw/1dffb71d0495bb2be953c489cd06a25656d974a4/docker-install.sh | bash`
```

Можно выполнить скрипт руками. Ниже контент [docker-install.sh](https://gist.githubusercontent.com/hellt/e8095c1719a3ea0051165ff282d2b62a/raw/1dffb71d0495bb2be953c489cd06a25656d974a4/docker-install.sh) из команды выше.

```bash
sudo apt-get remove docker docker-engine docker.io containerd runc

sudo apt-get update

sudo apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
```

3. Запуск Docker

```bash
sudo service docker start
```

4. Инсталляция контейнера с FRR (отмечу, что FRR контейнер идет не с самой последней версией FRR, но для наших лабораторных задач это не принципиально)

`sudo docker pull frrouting/frr`

5. Проверка получения образов

```
# sudo docker images
REPOSITORY                TAG       IMAGE ID       CREATED         SIZE
frrouting/frr             latest    d19bacb84eae   14 months ago   151MB
```

6. Тестовая топология в containerlab определяется специальным [yml файлом](https://containerlab.dev/manual/topo-def-file/).
Ниже конфигурация, которая будет использована, для первых двух лабораторных работ.

```yml
name: frrlab1_1
topology:
  nodes:
    router1:
      kind: linux
      image: frrouting/frr:latest
      binds:
        - router1/daemons:/etc/frr/daemons
    router2:
      kind: linux
      image: frrouting/frr:latest
      binds:
        - router2/daemons:/etc/frr/daemons
    router3:
      kind: linux
      image: frrouting/frr:latest
      binds:
        - router3/daemons:/etc/frr/daemons
    PC1:
     kind: linux
     image: frrouting/frr:latest
     binds:
        - PC1/daemons:/etc/frr/daemons
    PC2:
     kind: linux
     image: frrouting/frr:latest
     binds:
         - PC2/daemons:/etc/frr/daemons
    PC3:
     kind: linux
     image: frrouting/frr:latest
     binds:
         - PC3/daemons:/etc/frr/daemons
  links:
    - endpoints: ["router1:eth1", "router2:eth1"]
    - endpoints: ["router1:eth2", "router3:eth1"]
    - endpoints: ["router2:eth2", "router3:eth2"]
    - endpoints: ["PC1:eth1", "router1:eth3"]
    - endpoints: ["PC2:eth1", "router2:eth3"]
    - endpoints: ["PC3:eth1", "router3:eth3"]
```

Файл описывает кол-во и тип узлов, место хранения имиджей, а также топологическую связность между ними (раздел links).
Теперь давайте создадим иерархию дирректорий и положим туда наш конфиг.

```bash
# Создаем папку с лабораторной работой
# Подмените WORKDIR на релеватное для вас значение.
export WORKDIR=~/Documents/frrlab
mkdir -p ${WORKDIR}
cd ${WORKDIR}

# Создаем конфигурационный файл для frr.
# Мы используем редактор vi, но вы можете использовать
# любой редактор по вашему выбору.
# Содержимое файла описано выше.
vi frrlab1_1.yml

# Cоздаем папку для каждого маршрутизатора FRR:
cd ${WORKDID}
mkdir router1
mkdir router2
mkdir router3
mkdir PC1
mkdir PC2
mkdir PC3
```

Теперь создаем файл `daemons`, в нем описана конфигурация виртуального маршрутизатора FRR (какие протоколы маршрутизации нужны и пр. параметры), ниже конфигурация которая нам понадобится.

```
# нам нужно только несколько демонов в FRR: zebra, bgp, isis и static
zebra=yes
bgpd=yes
staticd=yes
isisd=yes

ospfd=no
ospf6d=no
ripd=no
ripngd=no
pimd=no
ldpd=no
nhrpd=no
eigrpd=no
babeld=no
sharpd=no
pbrd=no
bfdd=no
fabricd=no

#
# If this option is set the /etc/init.d/frr script automatically loads
# the config via "vtysh -b" when the servers are started.
# Check /etc/pam.d/frr if you intend to use "vtysh"!
#

vtysh_enable=yes
zebra_options=" -s 90000000 --daemon -A 127.0.0.1"
bgpd_options="   --daemon -A 127.0.0.1"
ospfd_options="  --daemon -A 127.0.0.1"
ospf6d_options=" --daemon -A ::1"
ripd_options="   --daemon -A 127.0.0.1"
ripngd_options=" --daemon -A ::1"
isisd_options="  --daemon -A 127.0.0.1"
pimd_options="  --daemon -A 127.0.0.1"
ldpd_options="  --daemon -A 127.0.0.1"
nhrpd_options="  --daemon -A 127.0.0.1"
eigrpd_options="  --daemon -A 127.0.0.1"
babeld_options="  --daemon -A 127.0.0.1"
sharpd_options="  --daemon -A 127.0.0.1"
staticd_options="  --daemon -A 127.0.0.1"
pbrd_options="  --daemon -A 127.0.0.1"
bfdd_options="  --daemon -A 127.0.0.1"
fabricd_options="  --daemon -A 127.0.0.1"

#MAX_FDS=1024
# The list of daemons to watch is automatically generated by the init script.
#watchfrr_options=""
# for debugging purposes, you can specify a "wrap" command to start instead
# of starting the daemon directly, e.g. to use valgrind on ospfd:
# ospfd_wrap="/usr/bin/valgrind"
# or you can use "all_wrap" for all daemons, e.g. to use perf record:
# all_wrap="/usr/bin/perf record --call-graph -"
# the normal daemon command is added to this at the end.
```

После создания файла daemons в папке router1 мы копируем этот файл в папку каждого из маршрутизаторов и РС (опционально, можно использовать общий для всех путь, но тогда придется поправить `frrlab1_1.yml`):

```bash
# Как и в прошлый раз подмените путь 
# на релевантный вам.
export WORKDIR=~/Documents/frrlab

cd ${WORKDIR}/router1
cp daemons router2/daemons
cp daemons router3/daemons
cp daemons PC1/daemons
cp daemons PC2/daemons
cp daemons PC3/daemons
```

7. После создания конфигурации делаем запуск containerlab

```bash
sudo clab deploy --topo frrlab1_1.yml
```

8. Проверка, что все контейнеры поднялись

```bash
sudo docker stats --no-stream
```

Пример вывода команды
```
NAME                   CPU %     MEM USAGE / LIMIT
clab-frrlab1_1-PC2       0.01%     19.21MiB / 12.27GiB   
clab-frrlab1_1-router1   0.01%     18.98MiB / 12.27GiB   
clab-frrlab1_1-PC1       0.01%     18.85MiB / 12.27GiB   
clab-frrlab1_1-PC3       0.01%     26.27MiB / 12.27GiB   
clab-frrlab1_1-router3   0.14%     18.91MiB / 12.27GiB   
clab-frrlab1_1-router2   0.17%     19.21MiB / 12.27GiB 
```

На этом шаге предварительные базовые настройки закончены.

# Лабораторная работа 1: Статическая маршрутизация
## Задание к лабораторной работе:
### 1.0 Разобраться с CLI (Command Line Interface) FRR следуя примеру в Приложении для РС1 и R1.
### 1.1 Настроить IP-адресацию на всех устройствах (контейнерах) согласно прилагаемой схеме.
### 1.2 Настроить статические маршруты на каждом маршрутизаторе (FRR), таким образом, чтобы:

1.2.1) Была IP-связность с lo (loopback) интерфейса R1 до lo интерфейсов R2 и R3 (аналогично от lo R2 до lo R1 и R3, от lo R3 до lo R1 и R2)

1.2.2) Была IP-связность между всеми РС

1.2.3) Разорвать (логически) линк между R1 и R2, проверить есть ли связность между РС1 и РС2, объясните полученный результат

### 1.3 Написать генератор конфигурации для остальных PC и R маршрутизаторов на Python
### 1.4 Написать скрипт на Python, делающий парсинг вывода следующих команд в читаемом формате, скрипт должен отображать с какого устройства осуществляется вывод, а для ping/traceroute также куда (на какое устройство) они делаются:
docker ps

sh run (с каждого устройства)

sh ip route (с каждого устройства)

sh int brief (с каждого устройства)

ping x.x.x.x (где x.x.x.x - адреса lo интерфейсов других R-маршрутизаторов, если пинг производится с R-маршрутизатора; адреса других РС-маршрутизаторов, если пинг производится с РС-маршрутизатора, пинг должен быть успешным)

traceroute x.x.x.x (где x.x.x.x - адреса lo интерфейсов других R-маршрутизаторов, если пинг производится с R-маршрутизатора; адреса других РС-маршрутизаторов, если пинг производится с РС-маршрутизатора, traceroute должен быть успешным и соответствовать сконфигурированным вами статическим маршрутам)

## Критерии оценки:
 ### 1.Приложить скрипт - генератор конфигурации для всех устройств и сгенерированные им файлы конфигурации (в имени файла должно быть имя соотв. устройства)
 ### 2.Приложить скрипт -парсер нужных команд по выводу состояния устройств (show команды+ping/traceroute) 
 ### 3.По п.1.2.3 своими словами написать несколько предложений, отвечающих на вопрос и объясняющих ситуацию c приложением подкрепляющих выводы show команд.

## Дополнительные уточнения по результатам общения в чате:

1) студенты пишут генератор конфигурации для топологии лабы
2) студенты должны также написать инструкцию к запуску генератора. 
3) в задание прикладывается сам генератор и сгенерированные им конфигурационные текстовые файлы в формате Имя+Фамилия студента_Имя устройства.conf (например, Иван_Иванов_PC1.conf, Иван_Иванов_R1.conf), а также инструкция по его запуску (куда выкладывать и как - TBD)
3) студенты пишут скрипт-парсер конфигурации, в виде программы, которой надо указать на входе  опции: между кем проверять связность (IP-адреса узлов или имена), с каких узлов считать  show-команды и вывести их на консоль (в модифицированном виде, например: 

```
ping 192.168.1.2
PING 192.168.1.2 (192.168.1.2): 56 data bytes
--- 192.168.1.2 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 4.037/4.644/5.251 ms ),
```
Соответственно парсер сам должен подключиться к нужным (заданным) устройствам, запустить требуемые команды и  собрать, обработать и выдать нужный вывод.
Парсер инструкция для него также прикладывается к заданию вместе с выводом для каждого устройства в формате Имя+Фамилия студента_Имя устройства_output.txt 
Например: Иван_Иванов_PC1_output.txt 



## Приложение:
### Пример настройки статической маршрутизации:
R1
### Часть 1. Настройка IP-адресов и проверка базовой IP-связности между соседними узлами
**1.Подключаемся к консоли маршрутизатора:**

```
~/Documents/frrlab$ sudo docker exec -it clab-frrlab1_1-router1 vtysh

Hello, this is FRRouting (version 8.4_git).
Copyright 1996-2005 Kunihiro Ishiguro, et al.
```

router1#

**2. Проверяем имеющиеся интерфейсы**
```
router1# show interface brief

Interface       Status  VRF             Addresses
---------------------------
eth0            up      default         172.20.20.2/24
                                        + 2001:172:20:20::2/64
eth1            up      default
eth2            up      default
eth3            up      default
lo              up      default
```

**3. Конфигурируем заданные IP-адреса на интерфейсах маршрутизатора (FRR)**

```
router1# conf
router1(config)# int lo0
router1(config-if)# ip address 10.10.10.1/32
router1(config-if)# int eth1
router1(config-if)# ip addr 192.168.1.1/24
router1(config-if)# int eth2
router1(config-if)# ip addr 192.168.2.1/24
router1(config-if)# int eth3
router1(config-if)# ip addr 192.168.11.1/24
router1(config-if)# do wr
```
Аналогично делаем для R2 и R3.

**4. Проверка непосредственной связности между маршрутизаторами:**

R1
```
router1# ping 192.168.1.2
PING 192.168.1.2 (192.168.1.2): 56 data bytes
64 bytes from 192.168.1.2: seq=0 ttl=64 time=0.500 ms
64 bytes from 192.168.1.2: seq=1 ttl=64 time=0.062 ms
64 bytes from 192.168.1.2: seq=2 ttl=64 time=0.055 ms
^C
--- 192.168.1.2 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 0.055/0.205/0.500 ms

router1# ping 192.168.2.3
PING 192.168.2.3 (192.168.2.3): 56 data bytes
64 bytes from 192.168.2.3: seq=0 ttl=64 time=8.042 ms
64 bytes from 192.168.2.3: seq=1 ttl=64 time=0.063 ms
^C
--- 192.168.2.3 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.063/4.052/8.042 ms
```

R2
```
router2# ping 192.168.3.3
PING 192.168.3.3 (192.168.3.3): 56 data bytes
64 bytes from 192.168.3.3: seq=0 ttl=64 time=1.130 ms
64 bytes from 192.168.3.3: seq=1 ttl=64 time=0.050 ms
64 bytes from 192.168.3.3: seq=2 ttl=64 time=0.048 ms
^C
--- 192.168.3.3 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 0.048/0.409/1.130 ms
```

PC1
1. Аналогично - подключаемся к консоли и назначаем IP-адреса

```
sudo docker exec -it clab-frrlab1_1-PC1 vtysh
PC1(config)# int eth1
PC1(config-if)# ip addr 192.168.11.4/24
PC1(config-if)# do wr
```

2. Проверяем связность до R1
```
PC1(config-if)# do ping 192.168.11.1
PING 192.168.11.1 (192.168.11.1): 56 data bytes
64 bytes from 192.168.11.1: seq=0 ttl=64 time=0.145 ms
64 bytes from 192.168.11.1: seq=1 ttl=64 time=0.126 ms
^C

--- 192.168.11.1 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.126/0.135/0.145 ms
```

Аналогичную операцию надо провести с РС2 и РС3.

**Часть 2. Настройка статической маршрутизации и проверка IP-связности между узлами**
R1
```
router1# conf
router1(config)# hostname R1
R1(config)# ip route 10.10.10.2/32 192.168.1.2 eth1
R1(config)# ip route 10.10.10.3/32 192.168.2.3 eth2
R1(config)# ip route 192.168.22.0/24 192.168.1.2 eth1
R1(config)# ip route 192.168.33.0/24 192.168.2.3 eth2
R1(config)# do wr
```

PC1 (PC2 и PC3 делаем аналогично, только меняем префиксы для соотв. сетей для РС и lo на R-маршрутизаторах)

```
PC1# sh run
Building configuration...
Current configuration:
!
frr version 8.4_git
frr defaults traditional
hostname PC1
!
ip route 10.10.10.0/24 192.168.11.1 eth1
ip route 192.168.22.0/24 192.168.11.1 eth1
ip route 192.168.33.0/24 192.168.11.1 eth1
!

interface eth1
ip address 192.168.11.4/24
exit
!
```
Проверка связности между РС

#PC1 <-> PC2

```
PC1# ping 192.168.22.4
PING 192.168.22.4 (192.168.22.4): 56 data bytes
64 bytes from 192.168.22.4: seq=0 ttl=62 time=0.124 ms
64 bytes from 192.168.22.4: seq=1 ttl=62 time=0.108 ms
64 bytes from 192.168.22.4: seq=2 ttl=62 time=0.196 ms
64 bytes from 192.168.22.4: seq=3 ttl=62 time=0.107 ms
^C

--- 192.168.22.4 ping statistics ---
4 packets transmitted, 4 packets received, 0% packet loss

round-trip min/avg/max = 0.107/0.133/0.196 ms
```

#PC1 <-> PC3

```
PC1# ping 192.168.33.4
PING 192.168.33.4 (192.168.33.4): 56 data bytes
64 bytes from 192.168.33.4: seq=0 ttl=62 time=0.080 ms
64 bytes from 192.168.33.4: seq=1 ttl=62 time=0.158 ms
64 bytes from 192.168.33.4: seq=2 ttl=62 time=0.084 ms
64 bytes from 192.168.33.4: seq=3 ttl=62 time=0.156 ms
^C

--- 192.168.33.4 ping statistics ---
4 packets transmitted, 4 packets received, 0% packet loss

round-trip min/avg/max = 0.080/0.119/0.158 ms
```

PC1#

Пример (логического) отключения  линка:

```
router1# conf
router1(config)# int eth1
router1(config-if)# shutdown
```

Проверка, что линк отключен:
```
router1(config-if)# do sh int eth1
Interface eth1 is down
Link ups:       1    last: 2024/02/02 13:07:53.63
Link downs:     3    last: 2024/02/03 11:31:10.08
vrf: default
index 39 metric 0 mtu 9500 speed 10000
flags: <BROADCAST,MULTICAST\>
Type: Ethernet
HWaddr: aa:c1:ab:00:fe:60
inet 192.168.1.1/24
Interface Type VETH
Interface Slave Type None
protodown: off
```

Необходимые команды на маршрутизаторах:

```bash
sh run
sh int brief
show ip route
show ip route x.x.x.x
ping x.x.x.x
traceroute x.x.x.x
```

# Лабораторная работа 2: Динамическая маршрутизация с использованием протокола ISIS 
![image](https://github.com/BorisH2018/SHAD_2024/assets/40805248/fd3765e0-4597-4296-a674-f81c2db3b49e)

## Задание к лабораторной работе:

## 1.Разобраться с CLI по настройке протокола ISIS на всех устройствах (контейнерах) согласно прилагаемой схеме (используется топология из Лабораторной работы 1) и примеру в Приложении, так чтобы:
### 1.1) Была IP-связность с lo (loopback) интерфейса R1 до lo интерфейсов R2 и R3 (аналогично от lo R2 до lo R1 и R3, от lo R3 до lo R1 и R2)

### 1.2) Была IP-связность между всеми РС, объяснить почему используется этот маршрут (2-3 предложения и подтверждающий вывод с маршрутизатора).

### 1.3) Разорвать (логически) линк между R1 и R2, проверить есть ли связность между РС1 и РС2, объясните полученный результат.

### 1.4) Дополнительное задание: Удалить на R1, на интерфейсе eth1 команду isis network point-to-point, объяснить в нескольких предложениях получившийся результат с приведением подтверждающих show команд с маршрутизатора.

### 2.Написать генератор конфигурации ISIS для остальных PC и R маршрутизаторов на Python (не забыть, что в нем нужна также и базовая конфигурация - IP-адреса итд.)
### 3. Написать скрипт на Python, делающий парсинг вывода следующих команд в читаемом формате, скрипт должен отображать с какого устройства осуществляется вывод, а для ping/traceroute также куда (на какое устройство) они делаются:
docker ps

sh run (с каждого устройства)

sh ip route (с каждого устройства)

ping x.x.x.x (где x.x.x.x - адреса lo интерфейсов других R-маршрутизаторов, если пинг производится с R-маршрутизатора; адреса других РС-маршрутизаторов, если пинг производится с РС-маршрутизатора, пинг должен быть успешным)

traceroute x.x.x.x (где x.x.x.x - адреса lo интерфейсов других R-маршрутизаторов, если пинг производится с R-маршрутизатора; адреса других РС-маршрутизаторов, если пинг производится с РС-маршрутизатора, traceroute должен быть успешным и соответствовать сконфигурированным вами статическим маршрутам)

show isis database

show isis database detail

### 4. После эмуляции разрыва линка R1 - R2 (п.1.3) приложить вывод этих же команд и короткое текстовое объяснение получившихся изменений.

### 5. После выполнения п.1.4 приложить текстовое описание и подтверждающие show-команды

## Критерии оценки:

Работающая IP-связность между всеми РС на основе протокола маршрутизации ISIS.

### 1. Приложить скрипт - генератор ISIS конфигурации для всех устройств и сгенерированные им файлы конфигурации (в имени файла должно быть имя соотв. устройства и название лабораторной)
### 2. Приложить скрипт -парсер нужных команд по выводу состояния устройств (show команды+ping/traceroute)
### 3. По п.1..3 своими словами написать несколько предложений, отвечающих на вопрос и объясняющих ситуацию и приложить вывод show-команд.
### 4. По дополнительному заданию в п.1.4 своими словами написать несколько предложений, отвечающих на вопрос и объясняющих ситуацию и приложить вывод show-команд.

Примечание 1: за выполненное дополнительное задание начисляются дополнительные баллы.


## Приложение:
### Пример настройки динамической маршрутизации с ISIS:
R1

**Часть 1. Настройка ISIS**
1.Подключаемся к консоли маршрутизатора

`$ sudo docker exec -it clab-frrlab1_1-router1 vtysh`

**2. Базовая настройка ISIS**

''''
router isis 1

is-type level-2-only

net 49.0001.1000.0000.1001.00

exit

interface lo0

ip router isis 1

isis passive

exit

interface eth1

ip address 192.168.1.1/24

ip router isis 1

isis circuit-type level-2-only

isis network point-to-point

exit

!
interface eth2

ip address 192.168.2.1/24

ip router isis 1

isis circuit-type level-2-only

isis network point-to-point

exit

!

interface eth3

ip address 192.168.11.1/24

ip router isis 1

isis circuit-type level-2-only

isis network point-to-point

exit
''''

Для РС и остальных R-маршрутизаторов провести аналогичные настройки. (параметры NET брать из схемы).

''''
PC1(config)# router isis 1

PC1(config-router)# net 49.0001.0000.0000.0001.00

PC1(config-router)# is-type level-2-only

PC1(config-router)# exit

PC1(config)# int lo

PC1(config-if)# ip router isis 1

PC1(config-if)# isis passive

PC1(config-if)# int eth1

PC1(config-if)# ip router isis 1

PC1(config-if)# isis network point-to-point

PC1(config-if)# isis circuit-type level-2-only

PC1(config-if)# do wr
''''

**Часть 2..Верификация**
''''
PC2# show isis interface

Area 1:

Interface   CircId   State    Type     Level

lo          0x0      Up       loopback L2

eth1        0x0      Up       p2p      L2

PC2# show isis interface detail

Area 1:

Interface: lo, State: Up, Passive, Circuit Id: 0x0

Type: loopback, Level: L2

[Level-2]Level-2) Information:

Metric: 10

Interface: eth1, State: Up, Active, Circuit Id: 0x0

Type: p2p, Level: L2

[Level-2](Level-2) Information:

Metric: 10, Active neighbors: 1

Hello interval: 3, Holddown count: 10 (pad)

CNSP interval: 10, PSNP interval: 2

IP Prefix(es):

192.168.22.4/24

IPv6 Link-Locals:

fe80::a8c1:abff:fe36:e031/64

PC2# show isis neighbor detail

Area 1:

router2

Interface: eth1, Level: 2, State: Up, Expires in 30s

Adjacency flaps: 1, Last: 1m23s ago

Circuit type: L2, Speaks: IPv4

SNPA: 2020.2020.2020

Area Address(es):

49.0001

IPv4 Address(es):

192.168.22.2

PC2# show isis route level-2

Area 1:

IS-IS L2 IPv4 routing table:

## Prefix           Metric  Interface  Nexthop       Label(s)

10.10.10.2/32    20      eth1       192.168.22.2  -

10.10.10.3/32    30      eth1       192.168.22.2  -

192.168.2.0/24   30      eth1       192.168.22.2  -

192.168.3.0/24   20      eth1       192.168.22.2  -

192.168.11.0/24  40      eth1       192.168.22.2  -

192.168.22.0/24  20      eth1       192.168.22.2  -

192.168.33.0/24  30      eth1       192.168.22.2  -

PC2# show ip route
Codes: K - kernel route, C - connected, S - static, R - RIP,

O - OSPF, I - IS-IS, B - BGP, E - EIGRP, N - NHRP,

T - Table, v - VNC, V - VNC-Direct, A - Babel, F - PBR,

f - OpenFabric,

> - selected route, * - FIB route, q - queued, r - rejected, b - backup

t - trapped, o - offload failure


K>* 0.0.0.0/0 [0/0] via 172.20.20.1, eth0, 2d00h50m

S>* 10.10.10.1/32 [1/0] via 192.168.22.2, eth1, weight 1, 2d00h05m

I   10.10.10.2/32 [115/20] via 192.168.22.2, eth1, weight 1, 00:01:58

S>* 10.10.10.2/32 [1/0] via 192.168.22.2, eth1, weight 1, 2d00h06m

I   10.10.10.3/32 [115/30] via 192.168.22.2, eth1, weight 1, 00:01:58

S>* 10.10.10.3/32 [1/0] via 192.168.22.2, eth1, weight 1, 2d00h04m

C>* 172.20.20.0/24 is directly connected, eth0, 2d00h50m

I>* 192.168.2.0/24 [115/30] via 192.168.22.2, eth1, weight 1, 00:01:58

I>* 192.168.3.0/24 [115/20] via 192.168.22.2, eth1, weight 1, 00:01:58

I   192.168.11.0/24 [115/40] via 192.168.22.2, eth1, weight 1, 00:01:58

S>* 192.168.11.0/24 [1/0] via 192.168.22.2, eth1, weight 1, 2d00h06m

I   192.168.22.0/24 [115/20] via 192.168.22.2, eth1 inactive, weight 1, 00:01:58

C>* 192.168.22.0/24 is directly connected, eth1, 2d00h06m

I   192.168.33.0/24 [115/30] via 192.168.22.2, eth1, weight 1, 00:01:58

S>* 192.168.33.0/24 [1/0] via 192.168.22.2, eth1, weight 1, 2d00h03m
''''

Обратите внимание, что несмотря на наличие маршрутов от протокола ISIS в таблице маршрутов, они все равно не используются маршрутизатором (он по-прежнему предпочитает статические маршруты в силу их более высокой степени предпочтительности или administrative distance). Поэтому их необходимо удалить на всех устройствах в сети:
''''
PC1
PC1# conf
`PC1(config)# no ip route 10.10.10.0/24 192.168.11.1 eth1

PC1(config)# no ip route 192.168.22.0/24 192.168.11.1 eth1

PC1(config)# no ip route 192.168.33.0/24 192.168.11.1 eth1

PC1(config)# do wr

PC1# show ip route

Codes: K - kernel route, C - connected, S - static, R - RIP,

O - OSPF, I - IS-IS, B - BGP, E - EIGRP, N - NHRP,

T - Table, v - VNC, V - VNC-Direct, A - Babel, F - PBR,

f - OpenFabric,

> - selected route, * - FIB route, q - queued, r - rejected, b - backup

t - trapped, o - offload failure


K>* 0.0.0.0/0 [0/0] via 172.20.20.1, eth0, 2d01h06m

I>* 10.10.10.2/32 [115/40] via 192.168.11.1, eth1, weight 1, 00:26:38

I>* 10.10.10.3/32 [115/30] via 192.168.11.1, eth1, weight 1, 00:27:07

C>* 172.20.20.0/24 is directly connected, eth0, 2d01h06m

I>* 192.168.2.0/24 [115/20] via 192.168.11.1, eth1, weight 1, 01:11:19

I>* 192.168.3.0/24 [115/30] via 192.168.11.1, eth1, weight 1, 00:26:38

I   192.168.11.0/24 [115/20] via 192.168.11.1, eth1 inactive, weight 1, 01:11:19

C>* 192.168.11.0/24 is directly connected, eth1, 2d00h46m

I>* 192.168.22.0/24 [115/40] via 192.168.11.1, eth1, weight 1, 00:26:38

I>* 192.168.33.0/24 [115/30] via 192.168.11.1, eth1, weight 1, 00:26:08

''''
Аналогично для других маршрутизаторов.

Просмотр LSDB на маршрутизаторе:
''''
PC1# show isis database

Area 1:

IS-IS [Level-2](Level-2) link-state database:`

LSP ID                  PduLen  SeqNumber   Chksum  Holdtime  ATT/P/OL

PC1.00-00                 83   0x0000000c  0x8f86    1005    0/0/0

router1.00-00             106   0x0000004d  0x8041    1108    0/0/0

router2.00-00             115   0x0000000d  0x142a     679    0/0/0

PC2.00-00                  83   0x00000007  0x5637     759    0/0/0

router3.00-00             134   0x0000000a  0x99aa    1087    0/0/0

PC3.00-00                  83   0x00000009  0x9488    1133    0/0/0

6 LSPs`

PC1# show isis database detail

Area 1:

IS-IS [Level-2](Level-2) link-state database:

LSP ID                  PduLen  SeqNumber   Chksum  Holdtime  ATT/P/OL

PC1.00-00            *     83   0x0000000c  0x8f86     981    0/0/0

Protocols Supported: IPv4

Area Address: 49.0001

Hostname: PC1

TE Router ID: 192.168.11.4

Router Capability: 192.168.11.4 , D:0, S:0

Extended Reachability: 1000.0000.1001.00 (Metric: 10)

IPv4 Interface Address: 192.168.11.4

Extended IP Reachability: 192.168.11.0/24 (Metric: 10)

router1.00-00             106   0x0000004d  0x8041    1084    0/0/0

Protocols Supported: IPv4

Area Address: 49.0001

Hostname: router1

TE Router ID: 10.10.10.1

Router Capability: 10.10.10.1 , D:0, S:0

`Extended Reachability: 3000.0000.3000.00 (Metric: 10)

`Extended Reachability: 0000.0000.0001.00 (Metric: 10)

Extended IP Reachability: 192.168.2.0/24 (Metric: 10)

Extended IP Reachability: 192.168.11.0/24 (Metric: 10)

[SNIP]
''''

Проверка IP-связности между РС:
''''

PC1# ping 192.168.22.4

PING 192.168.22.4 (192.168.22.4): 56 data bytes

64 bytes from 192.168.22.4: seq=0 ttl=61 time=0.157 ms

64 bytes from 192.168.22.4: seq=1 ttl=61 time=0.127 ms

64 bytes from 192.168.22.4: seq=2 ttl=61 time=0.175 ms

^C

--- 192.168.22.4 ping statistics ---

3 packets transmitted, 3 packets received, 0% packet loss

round-trip min/avg/max = 0.127/0.153/0.175 ms

PC1# traceroute 192.168.22.4

traceroute to 192.168.22.4 (192.168.22.4), 30 hops max, 46 byte packets

1  192.168.11.1 (192.168.11.1)  0.006 ms  0.008 ms  0.005 ms

2  192.168.2.3 (192.168.2.3)  0.004 ms  0.006 ms  0.005 ms

3  192.168.3.2 (192.168.3.2)  0.004 ms  0.013 ms  0.010 ms

4  192.168.22.4 (192.168.22.4)  0.007 ms  0.012 ms  0.009 ms

PC2# ping 192.168.11.4

`ING 192.168.11.4 (192.168.11.4): 56 data bytes

64 bytes from 192.168.11.4: seq=0 ttl=61 time=0.177 ms

64 bytes from 192.168.11.4: seq=1 ttl=61 time=0.200 ms

^C

--- 192.168.11.4 ping statistics ---

2 packets transmitted, 2 packets received, 0% packet loss

round-trip min/avg/max = 0.177/0.188/0.200 ms

PC2# traceroute 192.168.11.4

traceroute to 192.168.11.4 (192.168.11.4), 30 hops max, 46 byte packets

1  192.168.22.2 (192.168.22.2)  0.009 ms  0.007 ms  0.007 ms

2  192.168.3.3 (192.168.3.3)  0.005 ms  0.009 ms  0.023 ms

3  192.168.2.1 (192.168.2.1)  0.004 ms  0.009 ms  0.007 ms

4  192.168.11.4 (192.168.11.4)  0.005 ms  0.007 ms  0.005 ms

PC2#
''''

# Лабораторная работа 3: Дизайн IP-фабрики в ЦОД по заданным параметрам

## Задание к лабораторной работе: Спроектировать IP- фабрику по следующим параметрам:

### Написать скрипт на Python, рассчитывающий IP-фабрику ЦОД (кол-во необходимых коммутаторов каждого уровня и связность между ними), исходя из следующих параметров:

TBD

## Критерии оценки:
Приложить сам скрипт, текстовый файл с читаемым данными о количестве и типе коммутаторов каждого уровня и типе uplink портов между ними.
Дополнительное задание: графическая визуализация данной фабрики

# Лабораторная работа 4: Конфигурация IP-фабрики в ЦОД на основе протокола BGP
![image](https://github.com/BorisH2018/SHAD_2024/assets/40805248/a7c9d06d-ba0f-4a25-b7d0-5c1a68f17d80)

## Задание к лабораторной работе:

## По аналогии с лабораторными работами 1 и 2 (необходимо создать папки leaf1, leaf2, spine1, spine2, spine3, spine4 и скопировать в них конфигурацию FRR из уже существующей папки, например, router1, собрать и запустить топологию виртуальной IP-фабрики согласно прилагаемой схеме. Топологический файл для containerlab прилагается.
$ cat frrlab4.yml

name: frrlab4

topology:

  nodes:

    leaf1:

      kind: linux

      image: frrouting/frr:latest

      binds:

        - leaf1/daemons:/etc/frr/daemons

    leaf2:

      kind: linux

      image: frrouting/frr:latest

      binds:

        - leaf2/daemons:/etc/frr/daemons

    spine1:

      kind: linux

      image: frrouting/frr:latest

      binds:

        - spine1/daemons:/etc/frr/daemons

    spine2:

      kind: linux

      image: frrouting/frr:latest

      binds:

        - spine2/daemons:/etc/frr/daemons

    spine3:

      kind: linux

      image: frrouting/frr:latest

      binds:

        - spine2/daemons:/etc/frr/daemons

    spine4:

      kind: linux

      image: frrouting/frr:latest

      binds:

        - spine2/daemons:/etc/frr/daemons

    PC1:

     kind: linux

     image: frrouting/frr:latest

     binds:

        - PC1/daemons:/etc/frr/daemons

    PC2:

     kind: linux

     image: frrouting/frr:latest

     binds:

         - PC2/daemons:/etc/frr/daemons



  links:

    - endpoints: ["leaf1:eth1", "spine2:eth1"]

    - endpoints: ["leaf1:eth2", "spine1:eth2"]

    - endpoints: ["leaf1:eth4", "spine3:eth2"]

    - endpoints: ["leaf1:eth5", "spine4:eth1"]

    - endpoints: ["leaf2:eth2", "spine2:eth2"]

    - endpoints: ["leaf2:eth1", "spine1:eth1"]

    - endpoints: ["leaf2:eth4", "spine3:eth1"]

    - endpoints: ["leaf2:eth5", "spine4:eth2"]

    - endpoints: ["PC1:eth1", "leaf1:eth3"]

    - endpoints: ["PC2:eth1", "leaf2:eth3"]

## 2. Настроить на всех устройствах IP-адреса согласно схеме. Router ID - RID, - это адрес lo интерфейса.

## 3. Проверить IP-связность между всеми парами устройств через прямые линки. Пинг должен быть успешным везде.

## 4. Убедиться, что на устройствах нет ни статической, ни динамической (ISIS) маршрутизации

## 5. Настроить маршрутизацию по протоколу eBGP (IPv4 Unicast AFI), используя номера ASN со схемы и схему пиринга, каждое устройство должно анонсировать в eBGP только свою локальную подсеть (lo интерфейс)

## 6. Проверить IP-связность между lo интерфейсами РС1 и РС2

## 7. Написать скрипт на Python, генерирующий базовую и BGP конфигурацию для каждого устройства

## 8. Написать скрипт на Python, выводящий требуемые команды:
docker ps

sh run (с каждого устройства)

sh ip route (с каждого устройства)

ping x.x.x.x (где x.x.x.x - адрес другого РС-маршрутизаторов, пинг должен быть успешным)

traceroute x.x.x.x (где x.x.x.x - адреса lo интерфейса другого РС-маршрутизатора, traceroute должен быть успешным )

show ip bgp summary

show ip bgp neighbors (BGP state = Established) Выписать адрес используемый для NH (если будет делаться задание 7, то также выписать IPv6 адреса NH)

sh ip bgp ( BGP таблица), на ее основе описать используемый AS PATH между РС1 и РС2.
 На РС1 и РС2 посмотреть маршрутную информацию о lo интерфейса другого lo (show ip bgp 10.0.254.5 и show ip bgp 10.0.254.6)
## 9.Дополнительное задание на 5+: переделать BGP конфигурацию на каждом устройстве с учетом возможностей FRR по unnumbered пирингу используя имя интерфейса в качестве neighbor и использования IPv6 NH для IPv4 пиринга (RFC 5549).

## Критерии оценки:
Работающая IP-связность между РС1 и PC2 на основе протокола маршрутизации BGP.

1. ### Приложить скрипт - генератор базовой и BGP конфигурации для всех устройств и сгенерированные им файлы конфигурации (в имени файла должно быть имя соотв. устройства и название лабораторной)
1. ### Приложить скрипт -парсер нужных команд по выводу состояния для заданного устройства (show команды+ping/traceroute)
1. ### Не забыть про отражение в выводе используемого NH
1. ### По дополнительному заданию в п.9 , приложить модифицированный генератор конфигурации BGP, (проверить корректность работы с новой конфигурацией скрипта-парсера) и сгенерированные им файлы конфигурации (в имени файла должно быть имя соотв. устройства и название лабораторной)

Примечание: за выполненное дополнительное задание начисляются дополнительные баллы.