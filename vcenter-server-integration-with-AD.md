
https://github.com/user-attachments/assets/f612c5cf-e1bc-4ec0-b5bf-29792504d1cf


In the administration tab of my vcenter server I can configure my AD and SSO

![image](https://github.com/user-attachments/assets/c78ccaee-8d51-4615-ad84-c9570d93a5eb)

![image](https://github.com/user-attachments/assets/80aea1fe-3ffa-498a-b038-589a64e30915)

There are important prerequisites like:

- the servers can reach each other in general and through DNS

- The servers times are sync'd (for me, same NTP server)

### My problem with the time sync and my fix

![image](https://github.com/user-attachments/assets/a3bc4956-df47-40eb-80cb-0d5e7732a043)

- I know this is probably a problem with NTP because when I configured my vcenter server, ntp.pool.org was showing up as inaccessible so I set the time to host

`w32tm /config /manualpeerlist:"pool.ntp.org" /syncfromflags:manual /reliable:YES /update` on my AD server to sync with pool.ntp.org

- Getting vcenter to pool.ntp.org was a little harder. 

- nslookup of pool.ntp.org showed nothing.

- The primary DNS server being loopback I felt was no good. I edited it so primary was 10.0.17.4, and secondary was 8.8.8.8

![image](https://github.com/user-attachments/assets/a2e406ef-bfc6-4c5d-86e7-0b6286e1714a)

- you can't just edited the resolv.conf file and add hosts, because systemd-resolved process immediately overwrites it.

**My workaround was to remove the conf file, stop and disable systemd temporarily, add a new conf file with the nameservers, lock the file from being overwritten, and restart my network**

![image](https://github.com/user-attachments/assets/f24f25de-52a1-4f31-9ac7-b17f998a98f2)

- It worked and my vcenter server can access the same NTP time server as my AD, and I was able to integrate it smoothly from here forward. 



