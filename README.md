# Implementacion_red_y_router-CCNA-
Este proyecto consiste en el diseño e implementación de una red pequeña desde cero, utilizando un router Cisco y un switch para interconectar dispositivos finales, aplicando direccionamiento IPv4/IPv6 y medidas de seguridad básica.

# Topologia de la red

# Tabla de direcionamiento

# Configuracion Basica de R1

Router>enable

Router# configure terminal
        	
Enter configuration commands, one per line.  End with CNTL/Z.

Router(config)# hostname R1

R1(config)# enable secret class

R1(config)# line con 0

R1(config-line)# password cisco

R1(config-line)# login

R1(config-line)# service password-encryption

R1(config)# banner motd $Authorized Access Only!$

R1(config)# interface g0/0/0

R1(config-if)# ip address 192.168.0.1 255.255.255.0

R1(config-if)# no shutdown

R1(config-if)#

%LINK-5-CHANGED: Interface GigabitEthernet0/0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/0, changed state to up

R1(config-if)#interface g0/0/1

R1(config-if)# ip address 192.168.1.1 255.255.255.0

R1(config-if)# no shutdown

R1(config-if)#

%LINK-5-CHANGED: Interface GigabitEthernet0/0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/1, changed state to up

R1(config-if)# exit

R1(config)# exit

R1#

%SYS-5-CONFIG_I: Configured from console by console

R1# copy running-config startup-config

Destination filename [startup-config]? 

Building configuration...

[OK]

# Comprobacion conectividad PCA-PCB

-PCA

C:\>ping 192.168.0.3

Pinging 192.168.0.3 with 32 bytes of data:

Request timed out.

Reply from 192.168.0.3: bytes=32 time<1ms TTL=127

Reply from 192.168.0.3: bytes=32 time<1ms TTL=127

Reply from 192.168.0.3: bytes=32 time<1ms TTL=127


Ping statistics for 192.168.0.3:

    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
    
Approximate round trip times in milli-seconds:

    Minimum = 0ms, Maximum = 0ms, Average = 0ms

# Configuracion S1

Switch>enable

Switch# configure terminal

Enter configuration commands, one per line.  End with CNTL/Z.

Switch(config)# hostname S1

S1(config)# enable secret class

S1(config)# line con 0

S1(config-line)# password cisco

S1(config-line)# login

S1(config-line)# exit

S1(config)# service password-encryption

S1(config)# banner motd $Authorized Access Only!$

S1(config)# interface vlan 1

S1(config-if)# ip address 192.168.1.2 255.255.255.0

S1(config-if)# no shutdown

S1(config-if)#

%LINK-5-CHANGED: Interface Vlan1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up

S1(config-if)# exit

S1(config)# ip default-gateway 192.168.1.1

S1(config)# exit

S1#

%SYS-5-CONFIG_I: Configured from console by console

S1# copy running-config startup-config

Destination filename [startup-config]? 

Building configuration...

[OK]

# Acceso Seguro Remoto a R1

R1>enable

Password: 

R1# configure terminal

Enter configuration commands, one per line.  End with CNTL/Z.

R1(config)# ip domain-name academy.net

R1(config)# crypto key generate rsa

The name for the keys will be: R1.academy.net

Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 1024
% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]

R1(config)# username SSHuser secret cisco

*Mar 1 3:8:4.333: %SSH-5-ENABLED: SSH 1.99 has been enabled

R1(config)# line vty 0 4

R1(config-line)# login local

R1(config-line)# transport input ssh

# Verificacion de acceso remoto a SSH

C:\> ssh -l SSHuser 192.168.1.1

Password: 

Authorized Access Only!



    
