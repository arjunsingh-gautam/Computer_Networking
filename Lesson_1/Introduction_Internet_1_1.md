# <span style="color:orange">**Lesson-1.1 Introduction to Internet and Computer Networking**</span>

## <span style="color:yellow">**What is Computer Networks?**</span>

- Computer Networks is the study of how computer devices or electronic devices like laptops,mobile phones,sensors,embedded devices are connected to each other and able to communicate with each other
- It is the study of the Networking system and it's components both hardware and software which enables secure,robust,reliable communication between two electronic devices

## <span style="color:yellow">**Why we Networks?**</span>

- To be able to communicate and transmit information between electronic devices:**Sharing of Information**
- Computer Networking sets the foundation for Distribute Computing and Cloud Computing:ie **Sharing of Resources**

## <span style="color:yellow">**Components of Computer Networking System**</span>

- Electronic Devices(End-Systems/Hosts): Laptop,Mobile Phones,Embedded Devices
- Link Layer Devices(Enables Routing of Packets and create Transmission Links):Routers,Switches,Modems
- Transmission Media:
  - Wired: Optic Cables,Ethernet Cable
  - Wireless: Bluetooth,Wifi
- Networking Software: Which defines the rules establishing communication and passage of information over it and also manage entire transmission of information/packets from one device to other
  - OS
  - Protocols:TCP/IP,HTTPS,SMTP,FTP,DNS,Load Balancer etc.

## <span style="color:yellow">**What is Internet**</span>

- Internet:It is the network of network of millions of elctronics devices

![Working of Internet](/Networking/img/internet.png)

### <span style="color:lightgreen">**Movement of Packets between Hosts**</span>

![Packet Movement](/Networking/img/host_system.png)

## <span style="color:yellow">**What are Packets and Frames?**</span>

- Packets are pieces of data they are main vehicle of computer networks which carries the information
- Each Packet contains:
  - Header:source IP,destination IP,sequence number
  - Payload: Actual Data
- Packets are used to transfer data in Layer 3 Network and uses IP Addresses and Router to achieve it

- Frames are pieces of data are main vehicle of data transmission in Layer-2 Networks i.e LAN or intra-network transmission
- Each Frame contains:
  - Source and Destination MAC Address
  - Payload
- Frames are used to transfer data in Layer-2 Networks and uses MAC Addresses and Switches to achieve it

## <span style="color:yellow">**Switches and there working**</span>

- **Switches**: Switches are hardware devices which uses MAC address and routes frames from source to destination with LAN(Local Area Network)

![Switch Mechanism](/Networking/img/switch.png)

## <span style="color:yellow">**Why we need Packets?**</span>

- Packets: Are the main vehicle for data transmission in Computer Networking
- Imagine Computer Networks as a Network of Highways and Packets as vehicle carrying passenger(data) on the highway
- What is our Goal:

  - To achieve fast delivery of data over the network
  - To achieve robust communication
  - The process should be tolerant to failure
  - The movements of vehicle(packets) should be flexible and smooth and less prone to frictions

- If we send data without dividing it into small packets all of the above goals would not be achievable because
  - Large Data act as Bulky Vehicle and often slow transmission,consumes large bandwidth if any thing happen to the vehicle during transmission entire payload needs to be resend
  - By dividing data in to packets(small vehicles) we our able to achieve our goals with feasible Tradeoffs

## <span style="color:purple"> **Why We Break Data Into Packets (and Not Send It All at Once)**</span>

Imagine sending a huge file (say 5 GB) as **one single big chunk** across routers, switches, and networks.
This sounds simple but creates **massive problems**.

---

### **1. Reliability: If 1 bit is corrupted, you must resend EVERYTHING**

If a 5GB block is sent at once and **one tiny part** gets lost or corrupted:

➡️ You must resend the **entire 5GB**
➡️ That is extremely slow and inefficient
➡️ Network load becomes huge

### With packets:

- Data is cut into small pieces (like 1 KB, 1.5 KB, etc.)
- If only **one packet** is lost → only that packet is resent
- Saves time and bandwidth
- Ensures reliable transmission

---

### **2. Routers and Switches Cannot Store Huge Data**

Routers have **limited buffer memory**.

If a device sends a **huge 5GB block**:

- Router cannot store it
- It will drop the data
- Entire transmission fails

### Packets solve this:

Each packet is small (typically 1500 bytes) → easy for routers to queue and process.

---

### **3. Fairness Between Users**

If one user sends a massive block:

➡️ It will **hog the entire bandwidth**
➡️ No space left for other users
➡️ Causes network congestion

### Packet switching allows:

- Router interleaves packets from multiple users
- Everyone gets fair share of bandwidth
- No one monopolizes the line

---

### **4. Faster Transmission Over Multiple Paths**

Sending one big block → must follow one single path.
But Internet paths often become congested.

### Packets can take different routes

Packet 1 may go via Mumbai → Singapore
Packet 2 may go via Delhi → Japan

All arrive and get reassembled.

This makes the Internet faster and more resilient.

---

### **5. Efficient Use of Bandwidth**

If you send a giant chunk and network is busy:

➡️ Most of it gets dropped
➡️ Wasted bandwidth
➡️ User has to restart transmission

### Packets allow:

- Adaptive transmission
- Congestion control (TCP adjusts speed)
- No huge waste on failure

---

### **6. Supports Different Applications Simultaneously**

If you send everything as one big stream:

- Video calls, browsing, gaming would freeze
- Because bulky data blocks block the line

### Packet switching allows:

- Browsing
- Video streaming
- Gaming
- Messaging
  to work **at the same time**, because packets are interleaved.

---

## 🎯 **Why Direct Transfer Is NOT Used on the Internet**

| Problem                              | Description                                |
| ------------------------------------ | ------------------------------------------ |
| ❌ Resend entire data                | One small error → resend everything        |
| ❌ Routers cannot store large chunks | Memory limits                              |
| ❌ Bandwidth hogging                 | One user blocks all                        |
| ❌ No multiplexing                   | Different applications can’t share network |
| ❌ No alternative routes             | Single long flow → no flexibility          |
| ❌ High congestion                   | Network collapses easily                   |

---

## 🌟 **Tradeoff: Why Packets are Chosen**

### **Advantages of Packets**

- High reliability
- Efficient bandwidth use
- Fairness for all users
- Robustness (multiple paths)
- Error recovery per packet
- Scalable and fast

### **Disadvantages (Tradeoffs)**

- More overhead (each packet has headers)
- Reassembly needed at the receiver
- Slightly more processing in routers
- Out-of-order packets must be handled by TCP

But **these costs are very small** compared to the huge benefits.

---

## 🧠 **Simple Analogy**

Sending a huge block = sending a full truck without stops

- If it breaks → whole cargo lost
- Needs huge road space
- Blocks other traffic
- Cannot use multiple roads
- Slow to turn and route

Sending packets = many small cars

- If one car breaks → only one part lost
- Can take different routes
- Easy to manage traffic
- Uses roads efficiently

---

## <span style="color:yellow"> **What are ISPs?**</span>

**ISP** stands for **Internet Service Provider**.
It is a company or organization that **provides Internet access** to individuals, businesses, and other networks.

Examples in India: Jio, Airtel, BSNL, ACT, Hathway.

An ISP connects users to the global Internet through its own network infrastructure.

## ![ISPS](/Networking/img/isps.png)

### Role of ISPs

ISPs act as the **bridge** between your device and the rest of the Internet.
Without an ISP, your home or office cannot reach any website or online service.

Their main role is to:

1. **Provide Internet connectivity**
2. **Assign IP addresses**
3. **Route traffic between networks**
4. **Give access to DNS, email, hosting services**
5. **Maintain network infrastructure**

---

### Functions of ISPs in Computer Networks

Below are the core technical functions an ISP performs.

---

#### 1. Providing Access to the Internet

ISPs supply physical internet connections using:

- Fiber optics
- Copper cables (DSL)
- Mobile networks (4G/5G)
- Satellite connections
- Broadband or leased lines

They ensure you can reach websites and services worldwide.

---

#### 2. Assigning IP Addresses

When you connect to the Internet, your ISP assigns you:

- A **public IP address** (visible on the internet)
- Private IPs inside your home network (through your router using DHCP)

This makes your device reachable on the global network.

---

#### 3. Routing Data to the Internet

ISPs own routers that connect to:

- Other ISPs
- Internet backbone providers
- Data centers

Your packets travel from your home, to the ISP, into the Internet backbone, and then to destination servers.

---

#### 4. DNS Services (Domain Name System)

Most ISPs run their own DNS servers.
DNS translates domain names (like google.com) into IP addresses.

Your device usually queries your ISP’s DNS first.

---

#### 5. Network Management and Traffic Control

ISPs manage:

- Bandwidth allocation
- Quality of Service
- Load balancing
- Congestion control

Their infrastructure ensures smooth Internet performance.

---

#### 6. Providing Additional Services

Some ISPs also provide:

- Email services
- Web hosting
- VPNs
- Cloud storage
- Security services (firewalls, anti-DDoS)

---

#### 7. Peering with Other Networks

ISPs connect with:

- Other ISPs
- Content Delivery Networks (CDNs)
- Internet exchange points (IXPs)

Peering reduces cost and speeds up access to content.

Example: Jio and Airtel peering ensures low latency between their networks.

---

### Hierarchy of ISPs (Important for Exams)

ISPs are classified into tiers:

### Tier 1 ISP

- Operates the global Internet backbone
- No provider above them
  Examples: AT&T, Verizon, Tata Communications

### Tier 2 ISP

- Regional networks
- Purchase bandwidth from Tier 1 ISPs
- Sell to local ISPs

### Tier 3 ISP

- Local broadband providers
- Provide last-mile connection to homes

Your home connection (JioFiber, Airtel Xstream) is Tier 3 or Tier 2.

---

## <span style="color:yellow">**Protocols?**</span>

- **Protocols**: Protocols are the rules which are being followed to establish as stable,secure,reliable,errorless connection between two end-systems

![Protocols](/Networking/img/protocols.png)
