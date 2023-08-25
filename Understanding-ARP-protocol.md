### **Understanding ARP protocol**
Use the provided pcap file (Arp) to answer the following questions. 

**1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.**

   a. What is the 48-bit Ethernet address of your computer?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/2fad8486-6a64-4cb0-be87-d8360e83730b)

b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet address of gaia.cs.umass.edu? What device has this as its Ethernet address?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/d134e4c9-09fe-4a0e-8f8a-6f4561ee8f43)

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/59afd3e8-0267-485e-a823-5989d7e38029)

### **2. Answer the following questions based on the contents of the Ethernet frame containing the first byte of the HTTP response message.**

a. What is the value of the Ethernet source address?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/24310d07-bf7f-47dd-8545-0234b8a8e995)

b. What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/43c61bbe-ca11-4283-a842-a53d62582c8e)

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/1f09de85-0099-49a7-9293-1e257da535bd)

3. Answer the following questions based on the contents of the ARP Request packets.

a. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP request message?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/1537bf86-3eac-465b-966b-1cd1657efc1a)

b. Give the hexadecimal value for the two-byte Ethernet Frame type field. 

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/1450719e-8fde-4141-8beb-d70d87fd5571)

c. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/a3f53797-87ab-497e-9611-497ef00daa3f)

d. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/4a189c5d-a182-4dce-8bda-47db00419c24)

e. Does the ARP message contain the IP address of the sender?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/5c71e04c-3c34-4dec-ae97-2ee78c8cc858)

f. Where in the ARP request does the “question” appear –the Ethernet address of the machine whose corresponding IP address is being queried?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/bea33045-63cb-492c-aa27-c371486cdcd9)

**4.Answer the following questions based on the contents of the ARP Reply packets.**

a.How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/644eb582-2d4f-4fac-8d86-3769b9b58b5d)

b.What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/ce3b779e-14ac-4fc2-b78e-e69aff4c76f0)

c. Where in the ARP message does the “answer” to the earlier ARP request appear –the IP address of the machine having the Ethernet address whose corresponding IP address is being queried?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/3621098e-486f-44d4-a567-6ab76e3a6ce3)

d. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/f9870502-361e-410d-87ce-a79efc056a99)

e. There is yet another computer on this network, as indicated by packet 6 – another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?

![image](https://github.com/RagulKrishnan21/Understanding_ARP_protocol/assets/140303514/8d19ec15-05d6-4740-b383-8834890e085b)


From the above screenshot since our Ip address 192.168.1.105 and arp reply for the packet number 6 is will be sent to 192.168.1.104. So there is no reply from these packet to our system.





