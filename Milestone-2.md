## Gonna start off my changing the server IP from dhcp to static

# Windows Server

![image](https://github.com/user-attachments/assets/7c788fed-1705-44bd-8869-ccdd461a4d42)

> Win serv Iso -> into ESXi datastore

![image](https://github.com/user-attachments/assets/ae40bfef-cd2a-4cb6-a896-0c946bb714a5)

> Annoying trying to get ISOs on the cyber.local shared drive onto my personal laptop 😒

## Add VM

> 4 gb RAM
> 90 gb HDD
   > thin provision
> vm network adapter for now
> datastore ISO


![image](https://github.com/user-attachments/assets/7e228f74-bb63-4388-9241-64e257ffa643)

> Windows Server on the provisioned hard drive

![image](https://github.com/user-attachments/assets/720cc999-3eb8-49ec-ad25-d9e6cb71bfb1)

## Audit mode to use sysprep (system preparation)

> ctrl - shift - f3 on the admin creation screen

- sysprep screen 

![image](https://github.com/user-attachments/assets/81e7b010-5fef-465e-a651-8272592730e4)

- switch to manual updates 

![image](https://github.com/user-attachments/assets/85c1eb5d-eef2-49b1-9dc1-bde5412363b7)

- install updates 

![image](https://github.com/user-attachments/assets/20e8cd79-72f1-47b7-9ce0-d312fdeafcda)

- wget the script, run it, snapshot

- ssh from xubuntu box -> deployer@<IP-of-win-server>

From powershell cli:

1. Add the Administrative user password

![image](https://github.com/user-attachments/assets/9a90d7b4-0ab1-40ff-b780-1c593f7f4658)

![image](https://github.com/user-attachments/assets/e9ee7b91-1855-4351-954e-be4ec7df677d)

2. Give new network adapter an ip of 10.0.17.4/24 and a hostname of dc1
   - DNS and gateway pointing to vyos 10.0.17.2 initially

`sconfig` -> network settings

![image](https://github.com/user-attachments/assets/90897526-1463-43ed-9d52-c6da7727c962)

Or from powershell:
`# Set IP Address`
`New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.17.4 -PrefixLength 24 -DefaultGateway 10.0.17.2`



3. rename computer
 
`Rename-Computer -NewName "dc1-kevin" -Restart`

4. install adds (kevin.local)

![image](https://github.com/user-attachments/assets/f150dc1d-1bd3-4541-bbf4-755a90e136c2)

## problem - kevin.local won't install / breaks my win server device

![image](https://github.com/user-attachments/assets/79bc38d8-c5e3-43b9-91cb-c9160aa1cb71)

- All seems to be well, and it restarts:

![image](https://github.com/user-attachments/assets/2f9910f8-68d1-45bf-8fcc-8d8b81d553e6)

 and gives me  this 

- Was thinking that maybe DHCP is a requirement, so I fell back on a snapshot and tried to install that first, didn't work

- Going to fall back on an even further snapshot and sysprep again

- I sysprepped again and made sure I didn't screw the script up and AD DS works now

5. install dns
- A and PTR records for vcenter.kevin.local @10.0.17.3
- 480-fw as 10.0.17.2
- xubuntu-wan at 10.0.17.100
- dc1 PTR at 10.0.17.4

![image](https://github.com/user-attachments/assets/2f66c7b1-8690-4891-9971-6eda27b40dfd)

![image](https://github.com/user-attachments/assets/16ffa6aa-93b5-44f1-b52b-6b8e7152f151)


6. enable remote desktop

![image](https://github.com/user-attachments/assets/aa7d9598-9b97-4a25-a0d1-697effbc0de8)

7. install dhcp services

>  Install the DHCP Server role:

![image](https://github.com/user-attachments/assets/582997ab-8421-465d-8e63-119ebb0e9270)

  - scope from 10.0.17.101-150
  - router 10.0.17.2
 -dns 10.0.17.4

1. Configure DHCP Scope:

![image](https://github.com/user-attachments/assets/af58d37d-1e85-4104-a5a8-e56f1f38633c)

2. Configure scope options:

![image](https://github.com/user-attachments/assets/cf36ca5b-b194-49a6-a5ec-74584749d406)

8. named domain admin

1. Creation:

![image](https://github.com/user-attachments/assets/1620d458-6e3f-400f-8a30-2f5628cbb28b)

2. Add to group:

![image](https://github.com/user-attachments/assets/449eb355-3f6f-44c1-942d-8fce4f14d134)

**Final review**

https://github.com/user-attachments/assets/9f0fd63d-2ff3-42d7-ad62-8f27fdd79333


