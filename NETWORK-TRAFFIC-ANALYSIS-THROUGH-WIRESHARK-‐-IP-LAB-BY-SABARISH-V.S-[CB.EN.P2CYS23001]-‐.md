1. **Ping **

ping is the primary TCP/IP command used to troubleshoot connectivity, reachability, and name resolution.

![ping doc](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/94d12601-481f-4c88-a494-f03b8532a9e4)


a. Use ping on google.com and document your results on the output you received. [Find the IP address, Time to live value, and round-trip time value from the results you got].


![ping google](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/f2835030-1f6c-457b-81c8-ef1245d0db80)


* IP ADDRESS : [2404:6800:4002:82c::200e]
* TIME TO LIVE : 95ms,88ms,99ms,115ms
* ROUND TRIP TIME VALUE : Min->88ms, Max->115ms, Avg->99ms

All the three value are mentioned in the above screenshot.

b. By default, ping will send 4 packets to check the details, here you must send 8 packets to check the output over google.com. Explain the purpose of doing it.


![ping 8 packets](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/f30484ec-6ff2-43be-9368-4a99f716dcc7)


The purpose of sending more packets, in our case it is 8 packets instead of the default 4 when using the ping command is to obtain a more RELIABLE and accurate measurement of the network's performance and latency to a specific destination, which in our case is google.com.


c. Ping your local host. Explain the purpose of doing it.


![ping lh](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/97df4224-2e6b-4dcf-add6-e5a68caa6726)

Reason to ping localhost is just to check whether computer networking connection is working properly


**2.Traceroute command **


![Tracert](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/2cc05f6e-b483-4fee-9943-85fa4765b318)


-f option - Do not fragment packet


![trace -f](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/4b1da91b-a4fd-4f34-8f5b-2b8d8c24b552)


-q option - The '-q' option is used to set the number of queries per hop


![trace -q](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/bbfb70e9-52dd-4c72-98e0-5122f280f629)


-w option - The -w is used to set the response wait time in traceroute.


![trace -w](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/bfe7de7c-9343-4474-92f5-19d1a5660838)


a. Try tracert over google.com


![trace google](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/7bdcd433-41c3-430a-8888-41ebac8ea68e)


b. Type tracert -d google.com


![trace -d](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/7d8429e4-7b08-4af8-9222-adb19d08c697)


1. How many hops is your machine away from google.com?

Answer- 17

2.Wait for a while and execute the same command again. Is the output the same as the first time? Observe and compare the difference and explain the reason.

Answer- No

Reason is different hosts are on different networks and we have to take longer paths to get there. Different providers have their own rules about whose traffic they are willing to carry, so the path you take may be chosen for business reasons, not necessarily because it's the shortest.



**3.Netstat command**

![netstat help](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/ed07b8b9-347e-4be8-9c3b-ef9c5e38c533)


a. Use netstat to display information about the routing table.

netstat -r


![netstat -r](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/8a63e353-29c0-4462-b78a-15a9c9eca883)


b. Use netstat to display about ethernet statistics.

netstat -s


![netstat stat1](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/4e1f4aa7-0896-4558-987c-df7baafc0927)

![netstat stat2](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/7f86d3b4-9bba-4f10-a034-2ca2aea4c332)


4.**Nslookup command**


Nslookup is a command used mainly for troubleshooting DNS problems.

a. Use nslookup to find out the internet address of the domain amrita.edu.

![nslookup amrita](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/8ac3ad78-fbb4-4b4c-b624-cf52f0b3b90b)


b. What is the mail exchanger for the domain google.com.


![nslookup MX](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/90c01a2c-c633-4220-b4fd-c98043cda7f0)

c. What is the name server for amrita.edu.

![nslookup origin soa](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/78ca1df7-bfe2-4b72-9bf4-47b97516b462)



**5.ARP and RARP**

ARP denotes Address Resolution Protocol, retreives the receiver's physical address.
RARP denoted Reverse Address Resolution Protocol, retreives computer's logical address from its available server.

![arp](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/dc8252e3-37e1-490f-a1ff-aa6543a43666)

![rarp](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/2299b2de-2023-447e-bb5e-1287477ad76d)

a. Use arp command to find the gateway address and host systems hardware address.

    arp -en

![arp address](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/65f4d633-fa16-4130-9fc1-2e9f1aba3ba1)

b. How do you find the arp entries for a particular interface?

![arp particlar interface](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/3aec5a16-45c0-4b46-8d96-4116f7a401e7)


c. How do delete an arp entry?

 arp -d 172.20.10.1

d. How do you add an arp entry in arpcache?

 arp -Ds 172.20.10.1 f6:65:a6:c7:26:64


**6.TCPDUMP Tool**

![tcpdump](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/9dbcebbe-86b1-46cc-9d60-75f22b59c97f)


a. Using tcpdump, get the information about the general incoming network traffic with domain names.

![tcpdump -q](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/b02bb912-6adc-4fcd-8050-0fbcd5bbbbc7)


b. Using tcpdump, get the information about the general incoming network traffic with ip address on specific interface.

Get the interfaces available in the system.

![tcp -list-interface](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/63dd3fb2-d1fc-4473-8a82-4b56e6ea61eb)

![sudo specific interface](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/bc57c67b-8643-412e-ab33-d9cebc2d3f43)


**7.WIRESHARK**

![wireshark1](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/c7066bd6-375e-458a-a501-8ee27d612ac1)

1.You, as a SOC analyst noted that someone tried to send information (PING) to unknown IP address, and you are suspecting some malicious information might transferred in it. Analyze the traffic file.

![ping icmp wireshark](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/4d731b74-f492-40c7-90f0-2c83fd4c5e8e)


a.Find the data transferred

![data wireshark](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/892a2358-ca44-4b28-bbe2-12abb679841c)

b. Find the source and destination IP of that log.

![source dest wireshark](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/40b5cf41-a0a5-4ed9-bc99-0d1c1cf0eb96)

Source Address:192.168.31.89
Destination Address:192.168.31.16

c. Find the Data length (Bytes) and verify the checksum status on destination.

![data length wire](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/6379e9cc-b03f-4183-a5f6-3a0969b6467f)

Checksum status on destination is verfied and it is "disabled".

![checksum wireshark](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/e113950f-7dea-43f2-a75c-295e3a78b6ca)


2. Now you have found that some kind of file has been downloaded by insider in
unencrypted web traffic. Your task is to

![name type wireshark](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/9046bb3f-6cdd-44ba-ae13-0b53f45ad886)


a. Find the name and type of file.

Name->1.jpg

Type: image/jpeg

![type wireshark](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/a5f8ac5f-29c4-4ac4-9869-9751438078bd)

b. Export that file from that web traffic, then analyze the file for any secret information.

![export wireshark](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/78c00e06-d7ee-4b30-9a4b-0fa6f37b77c4)

![pic wireshark](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/97302fa8-a14b-4651-ae0f-eeb735678c3e)


c. Find the hostname in which the file is stored.

Hostname: Apache/2.4.25 (Debian)

![host name wireshark](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/ad66f613-ce16-40d3-b4b8-47aa144c2183)


3. Based upon their activities, auditing team has started investigation against them and found that the insider passed some sensitive information via call to someone. The traffic has been captured.

a. Analyze the traffic and find those conversations and extract the sensitive information in it:


![sip wireshark](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/ef13ed6a-9f2e-4c7f-99e0-9cd1d1eb3ecf)

2. Click telephony and select VOIP calls:

![image](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/bc2ac8f6-a47e-47d6-9cbf-fd4e45a7be15)

**3. To play the VoIP Call Uncheck the Limit Display Filter, Click Play Stream. **

![image](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/f0344e92-e1ef-4019-bad1-8bfb2bc72250)

b. Find the call-ID when the status of the call is ringing.

![call id](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/c6d3538d-cee1-4c5e-95f7-7d5b569eda88)

4. On further investigation, you have a suspect on some wireless device communications. List out the Bluetooth devices communications from this traffic and find the details about native Bluetooth adapter.

a. Analyze the captured WPA handshake from this traffic and report in detail about it to your administrator.

![wpa handshake wireshark](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/25dc09a5-6b94-4396-a854-5f9dc6f11bd5)

b. Geo locate all the endpoint of wireless devices:

![geolocation ](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/30cb8e64-fe45-490f-8487-76b1617f3516)

![geo map](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/783fc668-f4fc-49af-82da-c771985681c5)

c. Analyze the protocol level information transfer between wireless devices:

![protocol level info](https://github.com/sabu4947/Assignment-2--Wireshark/assets/54542719/e8ffdb6d-8d0f-408c-a6a8-ec77a6858bd7)









































