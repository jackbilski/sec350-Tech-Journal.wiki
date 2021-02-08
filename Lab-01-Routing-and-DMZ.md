Setting up RW01: 
1.Make sure that the box rw01 is on the correct network(SEC350-WAN)
2.Log in to the box using the default credentials that were provided 
3.Make a new user, the command is adduser(yourname), and to change the password would be the command passwd
4.In the top right corner, click on the network button, edit network connections, wired connection 1
5.Change to the IPv4 settings and input the IP address, subnet mask, and gateway that were provided to you


Configuring FW01:
1.Make sure the 3 network adapters are configured as follows
-NET1: WAN
-NET2: DMZ
-NET3: LAN
2.then you are going to want to configure your hostname, to do that input the command configure
3. then the command set system host-name fw1-yourname then enter, then the commands commit, save and exit is what you are going to do to change the hostname
4.To set the eth0 address do the following commands(do this for eth1 and eth2 as well, you do not need to delete the dhcp interface for all of them, just eth0 you will need to 
4.5.The commands you want to run configure, then delete interfaces ethernet eth0 address dhcp, then set interfaces ethernet eth0 address [address]/[netmask] then commit and save
5.Then you are going to want to set a description for all interfaces, to that you once again will go into configure, set interfaces ethernet eth0 description SEC350-WAN, commit, save, exit
6.Set the default gateway and DNS server to SEC-350-Gateway Firewall 
7.To do that after entering configure use the command, set protocols static route 0.0.0.0/0 next-hop GATEWAY, then the command set system-name-server GATEWAy, commit and save

Configure WEB01
1.Make sure network adapter is set to DMZ
2.Set your hostname with the command, hostnamectl set-hostname web01-yourname
3.To create a sudo user use the commands, useradd name, passwd name (password) and finally usermod -aG wheel name
4.To set IP information using NMTUI, have the IPv4 Address as the DMZ address, the gateway and DNS are that of the DMZ interface on fw01, and finally make sure the ens192 connection is activated

NAT and DNS forwarding on FW01
1.To start off enter configure, then set nat source rule 10 description "NAT FROM DMZ to WAN", then set nat source rule 10 outbound-interface eth0, then set nat source rule 10 source address the address given on the spreadsheet, finally set nat source rule 10 translation address masquerade, commit and save. 
2.For DNS forwarding, set service dns forwarding listen-address IP given on spreadsheet, set service dns forwarding allow-from IP given, commit and save

Configure log01
1.Make sure Log01 is on dmz network
2.Configure hostname
3.Set IP address to what is given to you and DNS and DHCP to what is given as well

Configure httpd on WEB01
1.Use the command sudo yum install httpd -y
2.To start httpd use the command systemctl start httpd
3.Make sure the file /var/www/html/index.html is there

Configure firewall on WEB01
1.Use the command firewall-cmd --permanent --add-port=443/tcp and firewall-cmd --permanent --add-port=80/tcp 

httpd on web01 from rw01
1.On rw01, edit connections, wired connection 1, ipv4 settings, routes
2.Then input the address that was given to you that allows the DMZ network and the netmask is 255.255.255.248 and the gateway is your WAN IP

configure rsyslog on log01
1.To do this use the command firewall-cmd --permanent --add-port=514/tcp and firewall-cmd --permanent --add-port=514/udp
2.Then go to /etc/rsyslog.conf file and uncomment the lines "#provides udp syslog receptions" and "# provides tcp syslog reception"
3.Then save and exit and to make sure the rsyslog file is listening use the command sudo netstat -tupan | grep 514

configure rsyslog on web01
1.First create the file /etc/rsyslog.d/sec350.conf on web01 and within this file type user.notice @Ip address
2.The meaning of the line above: user=syslog facility notice=syslog priority
@=UDP, @@ means TCP, so we are only going to send UDP IP address=Remote Syslog Server
3.Then test it from web01 to log01 by using the command sudo systemctl restart rsyslog then logger -t test TestFromWeb01name on web01, then on log01 use the command sudo tail /var/log/messages to see the test that was just done

RW01 --> SSH --> web01 --> SSH --> log01
1.To do this open the rw01 box and open a terminal, then ssh into the web01 box by using the command ssh user@ip address then do the same thing for log01 while still in the ssh terminal for web01 and you are done

