IP Tables and DDoS Protection
Attention: working with IPT on a remote machine is very dangerous, do not block your access to the server

Option # 1: Prohibition of entry from outside countries

* To facilitate the Polish developers made a script.
* [Download it] Be sure to configure the countries inside the script!
* Create the folder / root / ddos
* Enter: chmod + x count.sh
* We can configure the countries for which we deny the connection, they are configured in the file itself, open and edit.
* Enter: cd / root / ddos && ./count.sh
* Started, the script made changes to the IPtables

P.S: from personal experience I know that in most cases, they are milking from Asia, mainly China (the cheapest servers for a botnet)

Option # 2: Configuring connections

* Since there is one user per server connection, it is logical to make a limit.
* For this we use the "connlimit" mod.
* Enter: apt-get install user-mode-linux
* Now with this mod we will limit the number of connections to the login port
* Enter: iptables -A INPUT -p tcp --syn --dport 2106 -m connlimit --connlimit-above 20 -j REJECT
* - connlimit-above 20 - means that the login account for gradually 20 connections and no more than
* On the game server, I think it is not relevant to put such a limit, with the free space zabyutsya and no one will go
* But on the port mysql I would advise to put
* Type: iptables -A INPUT -p tcp --syn --dport 3306 -m connlimit --connlimit-above 30 -j REJECT

