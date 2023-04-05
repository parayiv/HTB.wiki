# Linux


##### list information about files that are currently opened by processes.
`code` 
lsof -i -P | grep LISTEN
		-i: specifies that the output should be limited to Internet-related files.
		-P: instructs lsof to not resolve port numbers to their corresponding service names. 

`code` 
7z l backup.zip		# List files inside zip		
`code` 
7z l -slt backup.zip 	# 7zip list files
`code` 
john --wordlist=/usr/share/wordlists/rockyou.txt hash

##### Dynamic Port Forwarding
Att> 
`code` 
ssh -fN -D 1080 root@<ip>
`code` 
socks5 127.0.0.1	1080	#/etc/proxychains.conf
`code`
 prxy_dns no 				#/etc/proxychains.conf ; if DNS isn't working properly

`code` 
proxychains kinit ray.duncan
`code`
proxychains smbclient -k -L hope.windcorp.htb
`code` 
proxychains smbclient -k //hope.windcorp.htb/Shares #login to SMB Shares


