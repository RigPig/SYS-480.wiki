[SYS-350](https://github.com/RigPig/SYS-350/wiki/Milestone-2-%E2%80%90-AD,-vCenter,-and-SSO-Integration) - A previous installation of vCenter if I need reference

- Note this is a new vcenter version from the last time I worked with it

- Vcenter ISO -> Hypervisor datastore

![{682AA08A-3148-4DEC-A704-AE74582207E7}](https://github.com/user-attachments/assets/cef724b2-23d6-4e97-b682-838629ed008c)

- ISO -> boot into my xubuntu device

-Snapshot beforehand

![image](https://github.com/user-attachments/assets/69b21de2-a64f-4bef-8f7a-768997c8a1ce)

-Bring up the vcenter installer via terminal

-note the directory and install package

![image](https://github.com/user-attachments/assets/aca2dd03-5f60-43aa-8501-643408c499c0)

# vCenter Server Installer

- Good GUI with 8 steps

- 2 stages, Deployment and Setup

## Deployment

![{96D6CDE8-27BA-4434-86D1-4A1CFF4A4368}](https://github.com/user-attachments/assets/c1992b3e-6968-4c8d-ac38-fdbd97c9cc24)

- Note default gateway of my vyos firewall

- Note DNS to my newly setup AD device

![{BE7105EB-EE3F-4276-A6E5-20A79C1B3527}](https://github.com/user-attachments/assets/65081973-e3b7-4550-8bee-5d59b6a50ad6)

- Note the port 

![{80E5FD7A-A661-4548-BFA5-4F205FE4C7D0}](https://github.com/user-attachments/assets/7e17e9fb-5900-4e83-83cb-0be5f33615fd)

## Setup

- Note the NTP server

> I changed it to sync with my ESXi host

![{ED3B0982-E46C-49D0-970A-D048D80F724B}](https://github.com/user-attachments/assets/43df61ba-a9ff-4057-8e30-002827a7b1d5)

- Note the SSO, later I will configure a SSO linked to my AD domain, kevin.local

![{339DA209-ECBC-469D-A88F-3004EAA5251C}](https://github.com/user-attachments/assets/d1ec4bec-bcf5-4a54-8db6-a35c87508826)

- Login to vSphere client UI

- Add my ESXi host

- It remembers my setup 😄 
![{E5ECDC37-9AE6-4F5E-A6B5-6C0F424E6AE4}](https://github.com/user-attachments/assets/4f43fb67-5ae0-4aa6-bcd9-1d4cb9b0425c)


