##  Initial Roadblock

* I am coming back to this fresh from a week. My Active Directory SSO has stopped working

> I switched my Identity Provider to AD over LDAP.

![image](https://github.com/user-attachments/assets/c4e3ae59-7fa2-46ee-91bd-4b05b3651e1d)

* Info to note with the screenshot below

1. Domain Admin DistinguishedName
2. Domain Controller hostname

![image](https://github.com/user-attachments/assets/50f46c20-4b00-4436-b6fe-63de64800bb5)


![image](https://github.com/user-attachments/assets/d84fc9d6-ccbe-4933-ad75-6ae5a8d642c2)

* Ok, I am back in vcenter as my domain admin. I can get started

![image](https://github.com/user-attachments/assets/80ff7b6d-76f1-4690-8261-b1d8c9cc6db8)

# PowerCLI and Ansible

- [Xubuntu dependencies for powercli and ansible](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies/) -> download onto my xubuntu controller

## Roadblock 2 - Xubuntu Controller can't access external DNS

- No going to google or greenmountaincyber to get these dependencies 

- Added DNS forwards on my AD DHCP server

![image](https://github.com/user-attachments/assets/e2f83b93-2010-45c3-a99b-1c9db596cf42)

- Ok back on track

> Note the variable storage in powershell to make things a bit easier

![image](https://github.com/user-attachments/assets/7d4f48a7-c4fd-4730-ad92-3b4a004c05ff)

> This is pretty neat and easy to setup

![image](https://github.com/user-attachments/assets/9f9b2dd3-1b3a-4e61-a80b-8c30c2ea94cc)

- Note my goal from here on out. I want these VMs as their own independent standalone bases for future use.

> {0} is a placeholder that gets replaced by $vm.name

> .linked is a suffix added to the formatted string.
![image](https://github.com/user-attachments/assets/a3d499a1-e6a2-442b-a11c-2baebafe00f9)

- Putting all of the variables of my vsphere objects to create a linked clone of my windows server (already exists because I ran this command before)

![image](https://github.com/user-attachments/assets/31c7a10a-2b6b-4ff0-9b1f-aac3a6e3aa87)

> Think about the use case of this sort of automation. An enterprise can rapidly deliver sysprepped and ready to go systems to be used. Availability uptime and creation is greatly increased.

- We can remove the initial linked VM I created, because I now have my fresh windows server and do not need to make any more linked clones of it. 



