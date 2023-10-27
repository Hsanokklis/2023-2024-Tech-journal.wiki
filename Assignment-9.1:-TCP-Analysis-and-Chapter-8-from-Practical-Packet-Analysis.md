# Transport Layer Protocols 

### Transmission Control Protocol (TCP) 

The  goal of ICP is to provide end-to-end reliability for the delivery of data. 

* defined by RFC 793

> RFC or "request for comments" is a formal document from the IETF that includes specifications and notes about internet an computer networking topics such as protocols. 
> * https://www.techtarget.com/whatis/definition/Request-for-Comments-RFC

handles data sequencing and error recovery and  ultimately **ensures that data gets where its supposed to go**

TCP is **connection oriented protocol** because it establishes a formal connection before transmitting data, tracks packet delivery and usually attempts to formally close communication channels when transmission is complete. 

* Many commonly used application-layer protocols rely on TCP and IP to deliver packets to their final destination. 

### TCP Packet Structure 

**Source Port** 

The port used to transmit the packet 

**Destination Port** 

The port which the packet will be transmitted 

**Sequence Number** 

The number used to identify a TCP segment. This field is used to ensure that parts of a data stream are not missing 

**Acknowledgement Number** 

The sequence number that is to be expected in the next packet from the other device taking part in the communication 

**Flags** 

The URG,ACK,PSH,RST,SYN, and FIN flags are used to identify the type of TCP packet being transmitted. 

**Window Size** 

The size of the TCP receiver buffer in bytes 

**Checksum** 

Used to ensure the contents of the TCP header and data are intact upon arrival 

**Urgent Pointer** 

If the URG flag is set, this field is examined for additional instructions for where the CPU should be after reading the date within the packet 

**Options** 

Various optional fields that can be specified in a TCP packet

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dd2ea4d5-3c82-4aa1-bef5-660b64a7b8e1)

### TCP Port Communication 

All TCP communication takes place using **source** and **destination** ports which can be found in every TCP header. 

> a **port** is like the jack on an old telephone switchboard; a switchboard operator would monitor a board of lights and plugs. When a light lit up he would connect with the caller, ask who they wanted to talk to and then connect her to the other party by plugging in a cable. Every call needed to have a source (the called) and a destination (the recipient) 

To transmit data to a particular application on a remote server or device a TCP packet must know the poet the remote service is listening on. **If you try and access an application on a port other than the one configured for use, the communication will fail.** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e54d010f-56e1-4246-bbc6-c9bf40bcd230)

* There are **65,535** available for communicating with TCP (they are divided into 2 groups: 
  - System port group 
    - known as the standard port or well known port group
    - from 1 to 1023 (ignoring 0 because its reserved) 
    - well known and established services fall in this category
  - Ephemeral port group 
    -  from 1024 to 65535
    - Only one service can communicate on a port at any given time, so source ports are selected randomly by OS's to make communications unique 







