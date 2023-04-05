# Linux


##### list information about files that are currently opened by processes.
```
lsof -i -P | grep LISTEN
		-i: specifies that the output should be limited to Internet-related files.
		-P: instructs lsof to not resolve port numbers to their corresponding service names. 

7z l backup.zip		# List files inside zip		
7z l -slt backup.zip 	# 7zip list files
john --wordlist=/usr/share/wordlists/rockyou.txt hash
```
##### Dynamic Port Forwarding
Att>  `ssh -fN -D 1080 root@<ip>`
```
socks5 127.0.0.1	1080	#/etc/proxychains.conf
prxy_dns no 				#/etc/proxychains.conf ; if DNS isn't working properly

proxychains kinit ray.duncan
proxychains smbclient -k -L hope.windcorp.htb
proxychains smbclient -k //hope.windcorp.htb/Shares #login to SMB Shares
```
