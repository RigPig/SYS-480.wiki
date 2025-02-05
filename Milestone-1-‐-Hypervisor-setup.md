https://github.com/user-attachments/assets/61dbcff9-577c-449f-99eb-6a584b0b3604

- Set vyos admin pass

- set eth0, the interface facing all my future devices in my network, and eth1, the interface facing outwards

> note configure mode

>  note this command that makes vyos forward all traffic to the campus cyber.local network gateway

`set protocols static route 0.0.0.0/0 next-hop 192.168.3.250`

- set ssh listen address and SSH'd from my xubuntu device to vyos

- set dns addresses and dns forwarding

- set a nat rule on eth0 for all 10.0.17.0/24 devices

