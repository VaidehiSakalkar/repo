  
\#include \<iostream.h\>  
\#include \<graphics.h\>  
\#include \<conio.h\>  
\#include \<string.h\>

\#define h 100  
\#define m 200  
\#define l 300  
\#define bw 50

void drawaxis(int n){  
    setcolor(WHITE);

    line(40,m,50\+bw\*n\+20,m);  
    line(40,h\-30,40,l\+30);

    outtextxy(10,h,"+V");  
    outtextxy(10,m,"0");  
    outtextxy(10,l,"-V");  
}

void unipolarNRZ(char s\[\]){  
    int n\=strlen(s);  
    int x\=50;

    for(int i\=0;i\<n;i\++){  
        if(s\[i\]\=='1'){  
            if(i\>0 && s\[i\-1\]\=='0')  
                line(x,m,x,h);

            line(x,h,x\+bw,h);

            if(i\<n\-1 && s\[i\+1\]\=='0')  
                line(x\+bw,h,x\+bw,m);  
        }  
        else  
            line(x,m,x\+bw,m);

        x\+=bw;  
    }  
}

void polarRZ(char s\[\]){  
    int n\=strlen(s);  
    int x\=50;

    for(int i\=0;i\<n;i\++){  
        if(s\[i\]\=='1'){  
            line(x,m,x,h);  
            line(x,h,x\+bw/2,h);  
            line(x\+bw/2,h,x\+bw/2,m);  
            line(x\+bw/2,m,x\+bw,m);  
        }  
        else{  
            line(x,m,x,l);  
            line(x,l,x\+bw/2,l);  
            line(x\+bw/2,l,x\+bw/2,m);  
            line(x\+bw/2,m,x\+bw,m);  
        }

        x\+=bw;  
    }  
}

void polarNRZL(char s\[\]){  
    int n\=strlen(s);  
    int x\=50,last,cur;

    for(int i\=0;i\<n;i\++){  
        if(s\[i\]\=='1')  
            cur\=h;  
        else  
            cur\=l;

        if(i\>0 && last\!=cur)  
            line(x,last,x,cur);

        line(x,cur,x\+bw,cur);

        last\=cur;  
        x\+=bw;  
    }  
}

void polarNRZI(char s\[\]){  
    int n\=strlen(s);  
    int x\=50,last\=h,cur;

    for(int i\=0;i\<n;i\++){  
        cur\=last;

        if(s\[i\]\=='1'){  
            if(last\==h)  
                cur\=l;  
            else  
                cur\=h;  
        }

        if(cur\!=last)  
            line(x,last,x,cur);

        line(x,cur,x\+bw,cur);

        last\=cur;  
        x\+=bw;  
    }  
}

void manchester(char s\[\]){  
    int n\=strlen(s);  
    int x\=50;

    for(int i\=0;i\<n;i\++){  
        if(s\[i\]\=='1'){  
            if(i\==0)  
                line(x,m,x,h);

            line(x,h,x\+bw/2,h);  
            line(x\+bw/2,h,x\+bw/2,l);  
            line(x\+bw/2,l,x\+bw,l);

            if(i\<n\-1 && s\[i\+1\]\=='1')  
                line(x\+bw,l,x\+bw,h);  
        }  
        else{  
            if(i\==0)  
                line(x,m,x,l);

            line(x,l,x\+bw/2,l);  
            line(x\+bw/2,l,x\+bw/2,h);  
            line(x\+bw/2,h,x\+bw,h);

            if(i\<n\-1 && s\[i\+1\]\=='0')  
                line(x\+bw,h,x\+bw,l);  
        }

        x\+=bw;  
    }  
}

void diffManchester(char s\[\]){  
    int n\=strlen(s);  
    int x\=50,last\=h;

    for(int i\=0;i\<n;i\++){  
        if(s\[i\]\=='0'){  
            if(last\==h){  
                line(x,h,x,l);  
                last\=l;  
            }  
            else{  
                line(x,l,x,h);  
                last\=h;  
            }  
        }

        line(x,last,x\+bw/2,last);

        if(last\==h){  
            line(x\+bw/2,h,x\+bw/2,l);  
            last\=l;  
        }  
        else{  
            line(x\+bw/2,l,x\+bw/2,h);  
            last\=h;  
        }

        line(x\+bw/2,last,x\+bw,last);

        x\+=bw;  
    }  
}

void bipolarAMI(char s\[\]){  
    int n\=strlen(s);  
    int x\=50,last\=l,cur;

    for(int i\=0;i\<n;i\++){  
        if(s\[i\]\=='1'){  
            if(last\==l)  
                cur\=h;  
            else  
                cur\=l;

            line(x,m,x,cur);  
            line(x,cur,x\+bw,cur);  
            line(x\+bw,cur,x\+bw,m);

            last\=cur;  
        }  
        else{  
            line(x,m,x\+bw,m);  
        }

        x\+=bw;  
    }  
}

void main(){  
    char str\[20\];  
    int ch;

    cout\<\<"Enter binary string: ";  
    cin\>\>str;

    int n\=strlen(str);

    cout\<\<"\\nLINE CODING\\n";

    cout\<\<"1. Unipolar NRZ\\n";  
    cout\<\<"2. Polar RZ\\n";  
    cout\<\<"3. Polar NRZ-L\\n";  
    cout\<\<"4. Polar NRZ-I\\n";  
    cout\<\<"5. Bipolar AMI\\n";  
    cout\<\<"6. Manchester\\n";  
    cout\<\<"7. Differential Manchester\\n";

    cout\<\<"Enter choice: ";  
    cin\>\>ch;

    int gd\=DETECT,gm;  
    initgraph(&gd,&gm,"C:\\\\TURBOC3\\\\BGI");

    drawaxis(n);

    switch(ch){  
        case 1:  
            unipolarNRZ(str);  
            break;

        case 2:  
            polarRZ(str);  
            break;

        case 3:  
            polarNRZL(str);  
            break;

        case 4:  
            polarNRZI(str);  
            break;

        case 5:  
            bipolarAMI(str);  
            break;

        case 6:  
            manchester(str);  
            break;

        case 7:  
            diffManchester(str);  
            break;

        default:  
            outtextxy(200,200,"Invalid choice");  
    }

    getch();  
    closegraph();  
}

→ convert digital data (0s and 1s) into electrical or optical signals for transmission over a communication medium**.**   
To connect a laptop to WAP u need WPC300n(antenna jaisa dikhta hai)![][image1]

Wireless config  
![][image2]  
![][image3]

Switch config→

| Mode | Prompt | Purpose |
| ----- | ----- | ----- |
| User EXEC | `Switch>` | Basic commands |
| Privileged EXEC | `Switch#` | Administrative commands |
| Global configuration | `Switch(config)#` | Configure the device |
| Interface configuration | `Switch(config-if)#` | Configure a particular port |

| From | To | Cable |
| ----- | ----- | ----- |
| Router G0/0 | Switch 0 Fa0/1 | Copper straight-through |
| Router G0/1 | Switch 1 Fa0/1 | Copper straight-through |
| Router G0/2 | Access Point Ethernet port | Copper straight-through |
| Switch 0 Fa0/2 | PC0 | Copper straight-through |
| Switch 0 Fa0/3 | PC1 | Copper straight-through |
| Switch 1 Fa0/2 | PC0(1) | Copper straight-through |
| Switch 1 Fa0/3 | PC1(1) | Copper straight-through |

# **Configure the switches**

We will create:

* VLAN 10 → COMPUTER  
* VLAN 20 → IT

Each switch will have its own VLAN, and its router-facing port will also belong to that VLAN.

## **Switch 0 configuration**

Click Switch 0 → CLI.

Enter:

```
enable
configure terminal

hostname Switch0

vlan 10
name COMPUTER
exit
```

Now assign the ports.

Fa0/1 connects to the router, while Fa0/2 and Fa0/3 connect to PCs.

```
interface range fastEthernet 0/1-3
switchport mode access
switchport access vlan 10
no shutdown
exit
```

Save the configuration:

```
end
copy running-config startup-config
```

## **Switch 1 configuration**

Click Switch 1 → CLI.

```
enable
configure terminal

hostname Switch1

vlan 20
name IT
exit
```

Assign the ports:

```
interface range fastEthernet 0/1-3
switchport mode access
switchport access vlan 20
no shutdown
exit
```

Save:

```
end
copy running-config startup-config
```

## **Verify switch configuration**

Run these commands on both switches:

**1\. Display VLAN information**

```
show vlan brief
```

It displays the VLAN IDs, names and assigned ports.

**2\. Display port status**

```
show interfaces status
```

**3\. Display MAC address table**

```
show mac address-table
```

This displays the MAC addresses learned by the switch and the ports on which they were learned.

**4\. Display running configuration**

```
show running-config
```

Important  
Notice that we have assigned the router-facing port Fa0/1 to the same VLAN as the PCs. This is important because the router interface is connected to that VLAN.

# **4\. Configure the router (Cisco 2911\)**

Click Router2 → CLI.

Enter privileged and global configuration mode:

```
enable
configure terminal

hostname Router2
```

Now configure all three interfaces.

## **Interface 1 – First LAN**

Connected to Switch 0\.

```
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
```

## **Interface 2 – Second LAN**

Connected to Switch 1\.

```
interface gigabitEthernet 0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
```

## **Interface 3 – Wireless LAN**

Connected to the Access Point.

```
interface gigabitEthernet 0/2
ip address 192.168.30.1 255.255.255.0
no shutdown
exit
```

Save the configuration:

```
end
copy running-config startup-config
```

## **Verify router configuration**

```
show ip interface brief
```

Pc and laptop config   
![][image4]  
Laptop ka 192.168.30.2

# **Test connectivity using ping**

This is one of the most important parts of your practical.

Open any PC → Desktop → Command Prompt.

### **Test 1: Ping within the same LAN**

From PC0:

```
ping 192.168.10.3
```

This tests communication between PC0 and PC1.

### **Test 2: Ping the default gateway**

From PC0:

```
ping 192.168.10.1
```

This checks whether PC0 can communicate with the router.

### **Test 3: Ping a different LAN**

From PC0:

```
ping 192.168.20.2
```

This checks communication between the two wired LANs through the router.

### **Test 4: Ping the wireless laptop**

From PC0:

```
ping 192.168.30.10
```

This checks communication between the wired network and wireless network.

### **Test 5: Ping the router's wireless interface**

```
ping 192.168.30.1
```

You can execute them from PC → Desktop → Command Prompt. 

| Command | Purpose | Example |
| ----- | ----- | ----- |
| `ping` | Tests connectivity | `ping 192.168.10.1` |
| `ipconfig` | Displays IP configuration | `ipconfig` |
| `ipconfig /all` | Displays detailed IP configuration | `ipconfig /all` |
| `arp -a` | Displays ARP cache | `arp -a` |
| `arp -d` | Deletes ARP cache entries | `arp -d` |
| `netstat` | Displays active connections | `netstat` |
| `netstat -an` | Displays connections and listening ports numerically | `netstat -an` |
| `nbtstat -n` | Displays local NetBIOS names | `nbtstat -n` |
| `nslookup` | Queries DNS | `nslookup google.com` |
| `route print` | Displays routing table | `route print` |
| `tracert` | Traces packet path | `tracert 192.168.20.2` |
| `pathping` | Combines route tracing and packet-loss analysis | `pathping 192.168.20.2` |
| `nmap` | Scans hosts and ports | `nmap 192.168.10.0/24` |

`pathping`, `nbtstat`, `nmap` and some options of `netstat` may not be implemented 

![][image5]  
Use router 2911 for 3 ethernet ports

![][image6]

**IP Addressing scheme**

| Device | Interface | IP address | Subnet mask |
| ----- | ----- | ----- | ----- |
| R1 | G0/0 | 192.168.1.1 | 255.255.255.0 |
| R1 | G0/1 | 10.0.12.1 | 255.255.255.252 |
| R2 | G0/0 | 192.168.2.1 | 255.255.255.0 |
| R2 | G0/1 | 10.0.12.2 | 255.255.255.252 |
| R2 | G0/2 | 10.0.23.1 | 255.255.255.252 |
| R3 | G0/0 | 192.168.3.1 | 255.255.255.0 |
| R3 | G0/1 | 10.0.23.2 | 255.255.255.252 |

### **Step 2: Configure R1 interfaces**

Click R1 → CLI.

Enter:

```
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.12.1 255.255.255.252
no shutdown
exit

end
```

### **Step 3: Configure R2 interfaces**

```
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.2.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.12.2 255.255.255.252
no shutdown
exit

interface gigabitEthernet 0/2
ip address 10.0.23.1 255.255.255.252
no shutdown
exit

end
```

### **Step 4: Configure R3 interfaces**

```
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.3.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.23.2 255.255.255.252
no shutdown
exit

end
```

### **Step 5: Verify interface configuration**

On each router, execute:

```
show ip interface brief
```

![][image7]

### **Step 6: Configure OSPF on R1**

```
enable
configure terminal

router ospf 1

network 192.168.1.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0

end
```

### **Step 7: Configure OSPF on R2**

```
enable
configure terminal

router ospf 1

network 192.168.2.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
network 10.0.23.0 0.0.0.3 area 0

end
```

### **Step 8: Configure OSPF on R3**

```
enable
configure terminal

router ospf 1

network 192.168.3.0 0.0.0.255 area 0
network 10.0.23.0 0.0.0.3 area 0

end
```

### **Step 9: Understand the OSPF commands**

| Command | Meaning |
| ----- | ----- |
| `router ospf 1` | Enables OSPF process with process ID 1 |
| `network` | Identifies interfaces on which OSPF should run |
| `0.0.0.255` | Wildcard mask |
| `area 0` | Places the interface in backbone area 0 |

**Wildcard mask:** It is the inverse of the subnet mask.

For example:

Subnet mask: `255.255.255.0`

Wildcard mask: `0.0.0.255`

Subnet mask: `255.255.255.252`

Wildcard mask: `0.0.0.3`

**Area 0:** It is the backbone area of OSPF. In a multi-area OSPF design, all other areas must connect to the backbone, directly or through a virtual link.

### **Step 10: Verify OSPF configuration**

Check OSPF neighbours:

```
show ip ospf neighbor
```

Check OSPF interfaces:

```
show ip ospf interface brief
```

Check routing table:

```
show ip route
```

| Code | Meaning |
| ----- | ----- |
| C | Connected – network directly connected to the router |
| L | Local – router's own interface IP |
| O | OSPF – route learned through OSPF |
| S | Static – manually configured route |
| R | RIP – learned through RIP |
| \* | Candidate default route |

To verify actual route exchange, run:

```
show ip route ospf
```

Check link-state database:

```
show ip ospf database
```

Check OSPF information:

```
show ip protocols
```

### 

### **Step 11: Test connectivity**

Use:

```
ping 192.168.3.1
```

For example, from R1, ping R3's LAN interface.

You can also use:

```
traceroute 192.168.3.1 --> identify path taken by pack from s to t
```

If the ping is successful, dynamic routing is working.

![][image8]

ospf v2-ipv4  
Ospf v4-ipv6

RIP

### **Step 4: Configure RIP on R1**

```
enable
configure terminal

router rip

version 2

network 192.168.1.0
network 10.0.0.0

no auto-summary

end
```

### **Step 5: Configure RIP on R2**

```
enable
configure terminal

router rip

version 2

network 192.168.2.0
network 10.0.0.0

no auto-summary

end
```

### **Step 6: Configure RIP on R3**

```
enable
configure terminal

router rip

version 2

network 192.168.3.0
network 10.0.0.0

no auto-summary

end
```

| Command | Meaning |
| ----- | ----- |
| `router rip` | Enables RIP routing |
| `version 2` | Enables RIPv2 |
| `network` | Enables RIP on interfaces belonging to the specified network |
| `no auto-summary` | Disables automatic classful route summarization |
| `end` | Exits configuration mode |

### **Step 8: Verify RIP configuration**

Execute:

```
show ip protocols
```

This displays the routing protocol information.

Check the routing table:

```
show ip route
```

Check interfaces:

```
show ip interface brief
```

### **Step 9: Understand routing table entries**

For example:

```
R 192.168.3.0/24 [120/2] via 10.0.12.2
```

Meaning:

| Component | Meaning |
| ----- | ----- |
| R | Route learned through RIP |
| 192.168.3.0/24 | Destination network |
| 120 | Administrative distance of RIP |
| 2 | Number of hops |
| 10.0.12.2 | Next-hop router |

**Remember:** RIP uses hop count as its metric. The maximum usable hop count is 15; 16 means unreachable.

### **Step 10: Test connectivity**

From R1:

```
ping 192.168.3.1
```

Also test:

```
traceroute 192.168.3.1
```

If the ping is successful, RIP routing is working.

\#include\<bits/stdc++.h\>  
\#include\<winsock2.h\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

int dataPos\[\]\={3,5,6,7,9,10,11,12};  
int par\[\]\={1,2,4,8};

string encode(string msg){  
    int bits\[13\]\={0};  
    for(int i\=0;i\<8;i\++){  
        bits\[dataPos\[i\]\]\=msg\[i\]\-'0';  
    }

    for(int p:par){  
        int parity\=0;  
        for(int i\=1;i\<=12;i\++){  
            if(p&i) parity^=bits\[i\];  
        }  
        bits\[p\]\=parity;  
    }

    string res\="";  
    for(int i\=0;i\<=12;i\++){  
        res\+=char(bits\[i\]\+'0');  
    }  
    return res;  
}

string decode(string msg){  
    int bits\[13\]\={0};  
    for(int i\=1;i\<=12;i\++){  
        bits\[i\]\=msg\[i\]\-'0';  
    }

    int syndrome\=0;  
    for(int p:par){  
        int parity\=0;    
        for(int i\=1;i\<=12;i\++){  
            if(p&i) parity^=bits\[i\];  
        }  
        if(parity) syndrome\+=p;  
    }

    if(syndrome){  
        cout\<\<"Error detected at position:"\<\<syndrome\<\<endl;  
        bits\[syndrome\]^=1;  
        cout\<\<"Error corrected"\<\<endl;  
    }  
    else cout\<\<"No error detected"\<\<endl;

    string res\="";  
    for(int p:dataPos){  
        res\+=char(bits\[p\]\+'0');  
    }  
    return res;  
}

void sender(string ip,string msg){  
    WSADATA wsa;  
    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET s\=socket(AF\_INET,SOCK\_DGRAM,0);

    sockaddr\_in recvAddress{};\[\]  
    recvAddress.sin\_family\=AF\_INET;  
    recvAddress.sin\_port\=htons(5000);  
    recvAddress.sin\_addr.s\_addr\=inet\_addr(ip.c\_str());

    string packet\="H";  
     
    for(char ch:msg){  
        string binary\=bitset\<8\>(ch)	.to\_string();  
        packet\+=encode(binary);  
    }  
    cout\<\<"\\nEncoded packet:"\<\<packet\<\<endl;

    sendto(s,packet.c\_str(),packet.size(),0,  
    (sockaddr\*)&recvAddress,sizeof(recvAddress));  
    cout\<\<"\\nPacket sent:"\<\<endl;

    closesocket(s);  
    WSACleanup();  
}  
	  
void receiver(){  
    WSADATA wsa;  
    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET s\=socket(AF\_INET,SOCK\_DGRAM,0);

    sockaddr\_in recvAddress{},senderAddress{};

    recvAddress.sin\_family\=AF\_INET;  
    recvAddress.sin\_port\=htons(5000);  
    recvAddress.sin\_addr.s\_addr\=INADDR\_ANY;

    bind(s,(sockaddr\*)&recvAddress,sizeof(recvAddress));

     char buffer\[65536\];  
    int len\=sizeof(senderAddress);

    cout\<\<"Waiting for packet..."\<\<endl;

    int n\=recvfrom(s,buffer,sizeof(buffer),0,  
    (sockaddr\*)&senderAddress,&len);

    if(n\<=0){  
        cout\<\<"Receive failed"\<\<endl;  
        closesocket(s);  
        WSACleanup();  
        return;  
    }

    string packet(buffer,n);  
    cout\<\<"Received packet:"\<\<packet\<\<endl;

    string res\="";  
    for(int i\=1;i\<packet.size();i\+=13){  
        string sub\=packet.substr(i,12);  
        string str\=decode(sub);  
        int val\=stoi(str);  
        res\+=char(val);  
    }

    cout\<\<"\\nRecovered message:"\<\<res\<\<endl;

    closesocket(s);  
    WSACleanup();  
}

int main(){  
    int ch;  
    cout\<\<"1. Sender\\n2\. Receiver\\nEnter choice:";  
    cin\>\>ch;

    if(ch\==1){  
        string ip,msg;  
        cout\<\<"Enter receiver IP:";  
        cin\>\>ip;

        cin.ignore();

        cout\<\<"Enter message:";  
        getline(cin,msg);

        sender(ip,msg);  
    }

    else if(ch\==2) receiver();

    else cout\<\<"Invalid choice"\<\<endl;  
    return 0;  
}

Run: g++ h.cpp \-o h.exe \-lws2\_32

Select:

```
1. Sender
2. Receiver
Enter choice: 2
```

The receiver should now wait for incoming packets.

Expected output

```
Receiver started...
Waiting for message...
```

## **Run the sender**

Open a **second terminal** in the same folder and execute:

```
hamming_udp.exe
```

Select:

```
1. Sender
2. Receiver
Enter choice: 1
```

For testing on the same laptop, enter:

```
Enter receiver IP: 127.0.0.1
Enter message: HELLO
```

stoi(string, position, base);

Crc  
\#include\<bits/stdc++.h\>  
\#include\<winsock2.h\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

\#define PORT 5001

string generator\="100000111";  
int n\=generator.size();

string divide(string msg){  
    string data\=msg;

    for(int i\=0;i\<=data.size()\-n;i\++){  
        if(data\[i\]\=='1'){  
            for(int j\=0;j\<n;j\++){  
                data\[i\+j\]\=(data\[i\+j\]\==generator\[j\])?'0':'1';  
            }  
        }  
    }

    return data.substr(data.size()\-n\+1);  
}

string encode(string msg){  
    string temp\=msg\+string(8,'0');  
    string rem\=divide(temp);  
    return msg\+rem;  
}

string decode(string msg){  
    string rem\=divide(msg);

    bool error\=false;  
    for(auto it:rem){  
        if(it\=='1'){  
            error\=true;  
            break;  
        }  
    }

    if(error) cout\<\<"Error detected"\<\<endl;  
    else cout\<\<"Error not detected"\<\<endl;

    return msg.substr(0,msg.size()\-n\+1);  
}

void sender(string ip,string msg){  
    WSADATA wsa;  
    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET s\=socket(AF\_INET,SOCK\_DGRAM,0);

    sockaddr\_in recev{};  
    recev.sin\_family\=AF\_INET;  
    recev.sin\_port\=htons(PORT);  
    recev.sin\_addr.s\_addr\=inet\_addr(ip.c\_str());

    string encoded\=encode(msg);  
    cout\<\<"\\nencoded packet:"\<\<encoded\<\<endl;

    sendto(s,encoded.c\_str(),encoded.size(),0,  
        (sockaddr\*)&recev,sizeof(recev));  
     
    cout\<\<"packet sent"\<\<endl;

    closesocket(s);  
    WSACleanup();  
}

void receiver(){  
    WSADATA wsa;  
    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET s\=socket(AF\_INET,SOCK\_DGRAM,0);

    sockaddr\_in sen{},rec{};

    rec.sin\_family\= AF\_INET;  
    rec.sin\_port \= htons(PORT);  
    rec.sin\_addr.s\_addr \= INADDR\_ANY;

    bind(s,(sockaddr\*)&rec,sizeof(rec));

    char buffer\[4096\];  
     
    int len\=sizeof(sen);  
    cout\<\<"waiting for packet"\<\<endl;

    int n\=recvfrom(s,buffer,sizeof(buffer),0,(sockaddr\*)&sen,&len);

    if(n\<=0){  
        cout\<\<"receiving failed"\<\<endl;  
        closesocket(s);  
        WSACleanup();  
        return;  
    }

    string packet(buffer,n);  
    cout \<\< "\\nReceived packet: " \<\< packet \<\< endl;  
    string recoveredMessage \= decode(packet);

    cout \<\< "\\nRecovered message: " \<\< recoveredMessage \<\< endl;

    closesocket(s);  
    WSACleanup();  
}

int main(){  
    int ch;  
    cout\<\<"1.sender\\n2.receiver\\nenter choice:";  
    cin\>\>ch;

    if(ch\==1){  
        string ip, msg;  
        cout \<\< "Enter receiver IP: ";  
        cin \>\> ip;  
        cin.ignore();  
        cout \<\< "Enter message: ";  
        getline(cin, msg);  
        sender(ip, msg);  
    }

    else if(ch\==2) receiver();

    else cout\<\<"\\ninvalid choice\\n";

    return 0;  
}

	

```
listen(serverSocket, backlog);
```

In Winsock, the actual function declaration is:

```
int listen(
    SOCKET s,
    int backlog
);
```

There are two parameters:

| Parameter | Meaning |
| ----- | ----- |
| `serverSocket` | The socket on which the server will listen for incoming connections. |
| `backlog` | Maximum length of the queue of pending connection requests. |

```
accept(serverSocket, address, addressLength);
```

| Parameter | Meaning |
| ----- | ----- |
| `s` | The listening socket of the server. |
| `addr` | Stores the client's IP address and port number. |
| `addrlen` | Stores the size of the address structure. |

![][image9]

`htons()` stands for **Host TO Network Short**. 

**port number from host byte order (computer's byte order) to network byte order (Big Endian)**. 

HELLO PRINTING

Server.cpp

\#include\<bits/stdc++.h\>

\#include\<winsock2.h\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

\#define PORT 5001

int main(){

    WSADATA wsa;

    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET serverSocket\=socket(AF\_INET,SOCK\_STREAM,0);

    sockaddr\_in serverAddr{};

    serverAddr.sin\_family \= AF\_INET;

    serverAddr.sin\_port \= htons(PORT);

    serverAddr.sin\_addr.s\_addr \= INADDR\_ANY;

    bind(serverSocket,(sockaddr\*)&serverAddr,sizeof(serverAddr));

    listen(serverSocket,5);

    cout\<\<"server is waiting for connections..."\<\<endl;

    SOCKET clientSocket\=accept(serverSocket,NULL,NULL);

    cout\<\<"client connected"\<\<endl;

    char buffer\[1024\]\={0};

    int byteRec\=recv(clientSocket,buffer,sizeof(buffer)\-1,0);

    if(byteRec\>0){

        buffer\[byteRec\]\='\\0';

        cout\<\<"\\nclient says: "\<\<buffer\<\<endl;

        string msg\="Hello client";

        send(clientSocket,msg.c\_str(),msg.size(),0);

    }

    closesocket(clientSocket);

    closesocket(serverSocket);

    WSACleanup();

    return 0;

}

Client.cpp

\#include\<bits/stdc++.h\>

\#include\<winsock2.h\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

\#define PORT 5001

int main(){

    WSADATA wsa;

    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET clientSocket\=socket(AF\_INET,SOCK\_STREAM,0);

    sockaddr\_in serverAddr{};

    serverAddr.sin\_family \= AF\_INET;

    serverAddr.sin\_port \= htons(PORT);

    serverAddr.sin\_addr.s\_addr \= inet\_addr("127.0.0.1");

    if(connect(clientSocket,(sockaddr\*)&serverAddr,

    sizeof(serverAddr))\==SOCKET\_ERROR){

        cout\<\<"connection failed"\<\<endl;

        closesocket(clientSocket);

        WSACleanup();

        return 1;

    }

    cout\<\<"connected to the server"\<\<endl;

    string msg\="Hello server";

    send(clientSocket,msg.c\_str(),msg.size(),0);

    cout\<\<"message sent to the server"\<\<endl;

    char buffer\[1024\]\={0};

    int byteRec\=recv(clientSocket,buffer,sizeof(buffer)\-1,0);

    if(byteRec\>0){

        buffer\[byteRec\]\='\\0';

        cout\<\<"\\nserver says: "\<\<buffer\<\<endl;

    }

    closesocket(clientSocket);

    WSACleanup();

    return 0;

}

FILE TRANSFER

[last prompt for code understanding](https://chatgpt.com/share/6b0f138b-fab4-83e8-93c1-4909f6491793) 

Server →

\#include\<bits/stdc++.h\>

\#include\<winsock2.h\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

\#define PORT 5001

int main(){

    WSADATA wsa;

    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET servers\=socket(AF\_INET,SOCK\_STREAM,0);

    sockaddr\_in server{};

    server.sin\_family\=AF\_INET;

    server.sin\_port\=htons(PORT);

    server.sin\_addr.s\_addr\=INADDR\_ANY;

    if(bind(servers,(sockaddr\*)&server,sizeof(server))\==SOCKET\_ERROR){

        cout\<\<"bind failed"\<\<endl;

        closesocket(servers);

        WSACleanup();

        return 1;

    }

    listen(servers,5);

    cout\<\<"waiting for connection"\<\<endl;

    SOCKET client\=accept(servers,nullptr,nullptr);

    cout\<\<"client connected"\<\<endl;

    ofstream file("received\_file",ios::binary);

    char buffer\[1024\];

    int brecv;

    while((brecv\=recv(client,buffer,sizeof(buffer),0))\>0){

        file.write(buffer,brecv);

    }

    file.close();

    cout\<\<"file received"\<\<endl;

    closesocket(client);

    closesocket(servers);

    WSACleanup();

    return 0;

}

Client → 

\#include\<bits/stdc++.h\>

\#include\<winsock2.h\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

\#define PORT 5001

int main(){

    WSADATA wsa;

    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET client\=socket(AF\_INET,SOCK\_STREAM,0);

    sockaddr\_in server{};

    server.sin\_family\=AF\_INET;

    server.sin\_port\=htons(PORT);

    server.sin\_addr.s\_addr\=inet\_addr("127.0.0.1");

    if(connect(client,(sockaddr\*)&server,sizeof(server))\==SOCKET\_ERROR){

        cout\<\<"connection failed"\<\<endl;

        closesocket(client);

        WSACleanup();

        return 1;

    }

    cout\<\<"connected to server"\<\<endl;

    string filename;

    cout\<\<"Enter filename: ";

    cin\>\>filename;

    ifstream file(filename,ios::binary);

    if(\!file){

        cout\<\<"file not found"\<\<endl;

        closesocket(client);

        WSACleanup();

        return 1;

    }

    char buffer\[1024\];

    while(file.read(buffer,sizeof(buffer)) \|\| file.gcount() \> 0){

        int byteRead \= file.gcount();

        int ttl\=0;

        while(ttl\<byteRead){

            int sent\=send(client,buffer\+ttl,byteRead\-ttl,0);

            if(sent\==SOCKET\_ERROR){

                cout\<\<"send failed"\<\<endl;

                closesocket(client);

                WSACleanup();

                return 1;

            }

            ttl\+=sent;

        }

    }

    file.close();

    shutdown(client,SD\_SEND);

    cout\<\<"file sent successfully"\<\<endl;

    closesocket(client);

    WSACleanup();

    return 0;

}

ARITHMETIC

Server → 

\#include\<bits/stdc++.h\>

\#include\<winsock2.h\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

\#define PORT 5001

int main(){

    WSADATA wsa;

    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET serverSocket\=socket(AF\_INET,SOCK\_STREAM,0);

    sockaddr\_in serverAddr{};

    serverAddr.sin\_family\=AF\_INET;

    serverAddr.sin\_port\=htons(PORT);

    serverAddr.sin\_addr.s\_addr\=INADDR\_ANY;

    bind(serverSocket,(sockaddr\*)&serverAddr,sizeof(serverAddr));

    listen(serverSocket,5);

    cout\<\<"server is waiting for connections..."\<\<endl;

    SOCKET clientSocket\=accept(serverSocket,NULL,NULL);

    cout\<\<"client connected"\<\<endl;

    double n1,n2,ans;

    char op;

    recv(clientSocket,(char\*)&n1,sizeof(n1),0);

    recv(clientSocket,(char\*)&n2,sizeof(n2),0);

    recv(clientSocket,&op,sizeof(op),0);

    switch(op){

        case '+':

            ans\=n1\+n2;

            break;

        case '-':

            ans\=n1\-n2;

            break;

        case '\*':

            ans\=n1\*n2;

            break;

        case '/':

            if(n2\!=0)

                ans\=n1/n2;

            else

                ans\=0;

                cout\<\<"Division by zero error"\<\<endl;

            break;

        default:

            cout\<\<"Invalid operator"\<\<endl;

    }

    send(clientSocket,(char\*)&ans,sizeof(ans),0);

    cout\<\<"Result sent to client:"\<\<ans\<\<endl;

    closesocket(clientSocket);

    closesocket(serverSocket);  

    WSACleanup();

    return 0;

}

Client →

\#include\<bits/stdc++.h\>

\#include\<winsock2.h\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

\#define PORT 5001

int main(){

    WSADATA wsa;

    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET clientSocket\=socket(AF\_INET,SOCK\_STREAM,0);

    sockaddr\_in serverAddr{};

    serverAddr.sin\_family\=AF\_INET;

    serverAddr.sin\_port\=htons(PORT);

    serverAddr.sin\_addr.s\_addr\=inet\_addr("127.0.0.1");

    connect(clientSocket,(sockaddr\*)&serverAddr,sizeof(serverAddr));

    double n1,n2,ans;

    char op;

    cout\<\<"Enter first number: ";

    cin\>\>n1;

    cout\<\<"Enter second number: ";

    cin\>\>n2;    

    cout\<\<"Enter operator (+,-,\*,/): ";

    cin\>\>op;

    send(clientSocket,(char\*)&n1,sizeof(n1),0);

    send(clientSocket,(char\*)&n2,sizeof(n2),0);

    send(clientSocket,&op,sizeof(op),0);

    cout\<\<"data sent to the server"\<\<endl;

    recv(clientSocket,(char\*)&ans,sizeof(ans),0);

    cout\<\<"Result from server: "\<\<ans\<\<endl;

    closesocket(clientSocket);

    WSACleanup();

    return 0;

}

4\. Trigonometry 

Server → 

\#include \<bits/stdc++.h\>

\#include \<winsock2.h\>

\#include \<cmath\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

\#define PORT 5001

\#define PI 3.1415

int main() {

    WSADATA wsa;

    WSAStartup(MAKEWORD(2,2), &wsa);

    SOCKET serverSocket \= socket(AF\_INET, SOCK\_STREAM, 0);

    sockaddr\_in server{};

    server.sin\_family \= AF\_INET;

    server.sin\_port \= htons(PORT);

    server.sin\_addr.s\_addr \= INADDR\_ANY;

    bind(serverSocket, (sockaddr\*)&server, sizeof(server));

    listen(serverSocket, 5);

    cout \<\< "Server waiting for client..." \<\< endl;

    SOCKET clientSocket \= accept(serverSocket, NULL, NULL);

    double angle, ans, radian;

    int choice;

    recv(clientSocket, (char\*)&angle, sizeof(angle), 0);

    recv(clientSocket, (char\*)&choice, sizeof(choice), 0);

    radian \= angle \* PI / 180.0;

    switch(choice) {

        case 1:

            ans \= sin(radian);

            break;

        case 2:

            ans \= cos(radian);

            break;

        case 3:

            ans \= tan(radian);

            break;

        case 4:

            if(angle \>= \-1 && angle \<= 1)

                ans \= asin(angle) \* 180.0 / PI;

            else

                ans \= NAN;

            break;

        case 5:

            if(angle \>= \-1 && angle \<= 1)

                ans \= acos(angle) \* 180.0 / PI;

            else

                ans \= NAN;

            break;

        case 6:

            ans \= atan(angle) \* 180.0 / PI;

            break;

        default:

            ans \= NAN;

    }

    send(clientSocket, (char\*)&ans, sizeof(ans), 0);

    cout \<\< "Result sent: " \<\< ans \<\< endl;

    closesocket(clientSocket);

    closesocket(serverSocket);

    WSACleanup();

    return 0;

}

Client → 

\#include \<bits/stdc++.h\>

\#include \<winsock2.h\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

\#define PORT 5001

int main() {

    WSADATA wsa;

    WSAStartup(MAKEWORD(2,2), &wsa);

    SOCKET clientSocket \= socket(AF\_INET, SOCK\_STREAM, 0);

    sockaddr\_in server{};

    server.sin\_family \= AF\_INET;

    server.sin\_port \= htons(PORT);

    server.sin\_addr.s\_addr \= inet\_addr("127.0.0.1");

    connect(clientSocket, (sockaddr\*)&server, sizeof(server));

    double angle, ans;

    int choice;

    cout \<\< "1. sin(x)\\n2\. cos(x)\\n3\. tan(x)";

    cout \<\< "\\n4\. asin(x)\\n5\. acos(x)\\n6\. atan(x)";

    cout \<\< "\\nEnter choice: ";

    cin \>\> choice;

    cout \<\< "Enter angle/value: ";

    cin \>\> angle;

    send(clientSocket, (char\*)&angle, sizeof(angle), 0);

    send(clientSocket, (char\*)&choice, sizeof(choice), 0);

    recv(clientSocket, (char\*)&ans, sizeof(ans), 0);

    if(isnan(ans))

        cout \<\< "Invalid input\!" \<\< endl;

    else

        cout \<\< "Result: " \<\< ans \<\< endl;

    closesocket(clientSocket);

    WSACleanup();

    return 0;

}

UDP 

File transfer

Client →

\#include\<bits/stdc++.h\>

\#include\<winsock2.h\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

\#define PORT 5001

int main(){

    WSADATA wsa;

    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET client\=socket(AF\_INET,SOCK\_DGRAM,0);

    sockaddr\_in server{};

    server.sin\_family\=AF\_INET;

    server.sin\_port\=htons(PORT);

    server.sin\_addr.s\_addr\=inet\_addr("127.0.0.1");

    cout\<\<"connected to server"\<\<endl;

    string filename;

    cout\<\<"Enter filename: ";

    cin\>\>filename;

    ifstream file(filename,ios::binary);

    if(\!file){

        cout\<\<"file not found"\<\<endl;

        closesocket(client);

        WSACleanup();

        return 1;

    }

    char buffer\[1024\];

    while(file.read(buffer,sizeof(buffer)) \|\| file.gcount() \> 0){

        int byteRead\=file.gcount();

        int sent\=sendto(client,buffer,byteRead,0,

                        (sockaddr\*)&server,sizeof(server));

        if(sent\==SOCKET\_ERROR){

            cout\<\<"send failed"\<\<endl;

            closesocket(client);

            WSACleanup();

            return 1;

        }

    }

    file.close();

    // Send empty datagram to indicate end of file

    sendto(client,"",0,0,(sockaddr\*)&server,sizeof(server));

    cout\<\<"file sent successfully"\<\<endl;

    closesocket(client);

    WSACleanup();

    return 0;

}

Server →

\#include\<bits/stdc++.h\>

\#include\<winsock2.h\>

\#pragma comment(lib,"ws2\_32.lib")

using namespace std;

\#define PORT 5001

int main(){

    WSADATA wsa;

    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET servers\=socket(AF\_INET,SOCK\_DGRAM,0);

    sockaddr\_in server{};

    server.sin\_family\=AF\_INET;

    server.sin\_port\=htons(PORT);

    server.sin\_addr.s\_addr\=INADDR\_ANY;

    if(bind(servers,(sockaddr\*)&server,sizeof(server))\==SOCKET\_ERROR){

        cout\<\<"bind failed"\<\<endl;

        closesocket(servers);

        WSACleanup();

        return 1;

    }

    cout\<\<"waiting for connection"\<\<endl;

    sockaddr\_in clientAddr{};

    int clientLen\=sizeof(clientAddr);

    ofstream file("received\_file",ios::binary);

    char buffer\[1024\];

    int brecv;

    while(true){

        brecv\=recvfrom(servers,buffer,sizeof(buffer),0,

                       (sockaddr\*)&clientAddr,&clientLen);

        if(brecv\==SOCKET\_ERROR)

            break;

        if(brecv\==0)

            break;

        file.write(buffer,brecv);

    }

    file.close();

    cout\<\<"file received"\<\<endl;

    closesocket(servers);

    WSACleanup();

    return 0;

}

Stop and wait 

Client →

\#include\<bits/stdc++.h\>  
\#include\<winsock2.h\>  
\#pragma comment(lib,"ws2\_32.lib")  
using namespace std;

int main(){  
    WSADATA wsa;  
    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET c\=socket(AF\_INET,SOCK\_DGRAM,0);

    sockaddr\_in sa{};  
    sa.sin\_family\=AF\_INET;  
    sa.sin\_port\=htons(5000);  
    sa.sin\_addr.s\_addr\=inet\_addr("127.0.0.1");

    int ttl\=8;  
    int seq\=0;  
    cout\<\<"sender started\\n";

    for(int i\=0;i\<ttl;i\++){  
        string msg\="packet\|"\+to\_string(i\+1)\+"\|seq\|"\+to\_string(seq);

        while(1){  
            cout\<\<"sent packet:"\<\<i\+1\<\<endl;  
            sendto(c,msg.c\_str(),msg.size(),0,(sockaddr\*)&sa,sizeof(sa));

            fd\_set readfds;  
            FD\_ZERO(&readfds);  
            FD\_SET(c,&readfds);

            timeval timeout{};  
            timeout.tv\_sec\=2;

            int act\=select(0,&readfds,NULL,NULL,&timeout);

            if(act\==SOCKET\_ERROR){  
                cout\<\<"select failed,"\<\<WSAGetLastError()\<\<endl;  
                closesocket(c);  
                WSACleanup();  
                return 1;  
            }

            if(\!act){  
                cout\<\<"timeout..resend packet:"\<\<seq\<\<endl;  
                continue;  
            }

            char buffer\[1024\]\={0};  
            sockaddr\_in sen{};  
            int len\=sizeof(sen);

            int n\=recvfrom(c,buffer,sizeof(buffer)\-1,0,(sockaddr\*)&sen,&len);

            if(n\>0){  
                buffer\[n\]\='\\0';  
                string msg(buffer);

                if(msg.find("ack\|")\==0){  
                    int ack\=stoi(msg.substr(4));  
                    if(ack\==seq){  
                        cout\<\<"received ack:"\<\<ack\<\<endl;  
                        seq^=1;  
                        break;  
                    }  
                }  
            }  
        }  
    }

    closesocket(c);  
    WSACleanup();

    return 0;  
}

Server →  
\#include\<bits/stdc++.h\>  
\#include\<winsock2.h\>  
\#pragma comment(lib,"ws2\_32.lib")  
using namespace std;

int main(){  
    WSADATA wsa;  
    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET s\=socket(AF\_INET,SOCK\_DGRAM,0);

    sockaddr\_in sa{};  
    sa.sin\_family\=AF\_INET;  
    sa.sin\_port\=htons(5000);  
    sa.sin\_addr.s\_addr\=INADDR\_ANY;

    bind(s,(sockaddr\*)&sa,sizeof(sa));

    cout\<\<"server started\\n";

    int exp\=0;

    while(1){  
        char buffer\[1024\]\={0};  
        sockaddr\_in sen{};  
        int len\=sizeof(sen);

        int n\=recvfrom(s,buffer,sizeof(buffer)\-1,0,(sockaddr\*)&sen,&len);

        if(n\>0){  
            buffer\[n\]\='\\0';  
            string msg(buffer);  
             
            //packet\|1\|seq\|0  
            int f\=msg.find("\|");  
            int sec\=msg.find("\|",f\+1);  
            int t\=msg.find("\|",sec\+1);

            int seq\=stoi(msg.substr(t\+1));  
            int pack\=stoi(msg.substr(f\+1,sec\-f\-1));

            if(seq\==exp){  
                cout\<\<"received packet:"\<\<pack\<\<"\\tseq:"\<\<seq;  
                exp^=1;  
            }  
            else cout\<\<"duplicate packet";

            string ack\="ack\|"\+to\_string(seq);  
            sendto(s,ack.c\_str(),ack.size(),0,(sockaddr\*)&sen,len);  
            cout\<\<"sent:"\<\<ack\<\<endl;  
        }  
    }

    closesocket(s);  
    WSACleanup();

    return 0;  
}

GBN  [https\://chatgpt.com/share/6b119d82-431c-83ec-b624-2ab24547a78c](https://chatgpt.com/share/6b119d82-431c-83ec-b624-2ab24547a78c)

Client 

\#include\<bits/stdc++.h\>  
\#include\<winsock2.h\>  
\#pragma comment(lib,"ws2\_32.lib")  
using namespace std;

int main(){  
    WSADATA wsa;  
    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET c\=socket(AF\_INET,SOCK\_DGRAM,0);

    sockaddr\_in sa{};  
    sa.sin\_family\=AF\_INET;  
    sa.sin\_port\=htons(5000);  
    sa.sin\_addr.s\_addr\=inet\_addr("127.0.0.1");

    int ttl\=8;  
    int ws\=4;  
    int b\=0,ns\=0;

    cout\<\<"gbn client started\\n";

    while(b\<ttl){  
        ns\=b;

        // Send current window  
        while(ns\<ttl && ns\<b\+ws){  
            string msg\="data\|"\+to\_string(ns)\+"\|msg-"\+to\_string(ns);

            sendto(c,msg.c\_str(),msg.size(),0,  
                   (sockaddr\*)&sa,sizeof(sa));

            cout\<\<"sent packet:"\<\<ns\<\<endl;  
            ns\++;  
        }

        // Receive ACKs until window is acknowledged or timeout  
        while(b\<ns){

            fd\_set readfds;  
            FD\_ZERO(&readfds);  
            FD\_SET(c,&readfds);

            timeval timeout{};  
            timeout.tv\_sec\=2;

            int act\=select(0,&readfds,NULL,NULL,&timeout);

            if(act\==SOCKET\_ERROR){  
                cout\<\<"select failed\\n"\<\<WSAGetLastError()\<\<endl;  
                closesocket(c);  
                WSACleanup();  
                return 1;  
            }

            if(act\==0){  
                cout\<\<"timeout\\n";  
                cout\<\<"retransmit from frame:"\<\<b\<\<endl;

                // Retransmit all outstanding packets  
                for(int i\=b;i\<ns;i\++){  
                    string msg\="data\|"\+to\_string(i)\+"\|msg-"\+to\_string(i);

                    sendto(c,msg.c\_str(),msg.size(),0,  
                           (sockaddr\*)&sa,sizeof(sa));

                    cout\<\<"retransmitted packet:"\<\<i\<\<endl;  
                }

                continue;  
            }

            char buffer\[1024\]\={0};

            sockaddr\_in sen{};  
            int len\=sizeof(sen);

            int n\=recvfrom(c,buffer,sizeof(buffer)\-1,0,  
                           (sockaddr\*)&sen,&len);

            if(n\>0){  
                buffer\[n\]\='\\0';

                string ackm(buffer);

                if(ackm.find("ack\|")\==0){  
                    int ack\=stoi(ackm.substr(4));

                    cout\<\<"received ack:"\<\<ack\<\<endl;

                    if(ack\>=b && ack\<ns){  
                        b\=ack\+1;  
                    }  
                }  
            }  
        }  
    }

    string end\="end";

    sendto(c,end.c\_str(),end.size(),0,  
           (sockaddr\*)&sa,sizeof(sa));

    cout\<\<"all packets transmitted\\n";

    closesocket(c);  
    WSACleanup();

    return 0;  
}

Server  
\#include\<bits/stdc++.h\>  
\#include\<winsock2.h\>  
\#pragma comment(lib,"ws2\_32.lib")  
using namespace std;

int main(){  
    WSADATA wsa;  
    WSAStartup(MAKEWORD(2,2),&wsa);

    SOCKET s\=socket(AF\_INET,SOCK\_DGRAM,0);

    sockaddr\_in sa{};  
    sa.sin\_family\=AF\_INET;  
    sa.sin\_port\=htons(5000);  
    sa.sin\_addr.s\_addr\=INADDR\_ANY;

    bind(s,(sockaddr\*)&sa,sizeof(sa));

    cout\<\<"gbn server started\\n";

    int exp\=0;  
    bool dropped2\=false;

    while(1){  
        char buffer\[1024\]\={0};

        sockaddr\_in c{};  
        int len\=sizeof(c);

        int n\=recvfrom(s,buffer,sizeof(buffer)\-1,0,(sockaddr\*)&c,&len);

        if(n\>0){  
            buffer\[n\]\='\\0';

            string msg(buffer);

            if(msg\=="end"){  
                cout\<\<"trasmission completed"\<\<endl;  
                break;  
            }

            //data\|1\|msg-1  
            int f\=msg.find("\|");  
            int sec\=msg.find("\|",f\+1);

            if(f\==string::npos \|\| sec\==string::npos) continue;

            string type\=msg.substr(0,f);  
            if(type\!="data") continue;

            int seq\=stoi(msg.substr(f\+1,sec\-f\-1));

            if(seq\==2 && \!dropped2){  
                dropped2\=true;  
                cout\<\<"lost packet 2(stimulated)\\n";  
                continue;  
            }

             
            int ack;

            if(seq\==exp){  
                cout\<\<"received packet:"\<\<seq\<\<endl;  
                ack\=seq;  
                exp\++;  
            }  
            else{  
                cout\<\<"out of order packet arrived\\ndiscarded packet:"\<\<seq\<\<endl;  
                ack\=exp\-1;  
            }

            string ackm\="ack\|"\+to\_string(ack);  
            sendto(s,ackm.c\_str(),ackm.size(),0,(sockaddr\*)&c,len);

            cout\<\<"ack sent:"\<\<ack\<\<endl;  
             
        }  
    }

    closesocket(s);  
    WSACleanup();

    return 0;  
}

Selective Repeat  
Client  
\#include \<iostream\>  
\#include \<string\>  
\#include \<algorithm\>  
\#include \<winsock2.h\>  
\#include \<ws2tcpip.h\>

\#pragma comment(lib, "ws2\_32.lib")

using namespace std;

int main() {

    WSADATA wsa;  
    WSAStartup(MAKEWORD(2, 2), &wsa);

    SOCKET sock \= socket(AF\_INET, SOCK\_DGRAM, 0);

    sockaddr\_in receiver{};  
    receiver.sin\_family \= AF\_INET;  
    receiver.sin\_port \= htons(5000);  
    receiver.sin\_addr.s\_addr \= inet\_addr("127.0.0.1");

    int totalPackets \= 8;  
    int windowSize \= 4;

    bool acked\[8\] \= {};  
    bool sent\[8\] \= {};

    int base \= 0;

    cout \<\< "Selective Repeat Sender started\\n";  
    cout \<\< "Window size \= " \<\< windowSize \<\< endl;

    while (base \< totalPackets) {

        // Send unsent packets within current window  
        for (int i \= base;  
             i \< min(base \+ windowSize, totalPackets);  
             i\++) {

            if (\!sent\[i\]) {

                string msg \= "DATA\|" \+ to\_string(i) \+  
                             "\|" \+ to\_string(totalPackets) \+  
                             "\|Message-" \+ to\_string(i);

                sendto(sock, msg.c\_str(), msg.length(), 0,  
                       (sockaddr\*)&receiver, sizeof(receiver));

                sent\[i\] \= true;

                cout \<\< "Sent packet " \<\< i \<\< endl;  
            }  
        }

        // Wait for ACK for 2 seconds  
        fd\_set readfds;

        FD\_ZERO(&readfds);  
        FD\_SET(sock, &readfds);

        timeval timeout{};  
        timeout.tv\_sec \= 2;

        int activity \= select(0, &readfds, nullptr,  
                              nullptr, &timeout);

        if (activity \== 0) {

            cout \<\< "\\nTimeout\!\\n";

            cout \<\< "Retransmitting only unacknowledged "  
                 \<\< "packets\\n";

            // Retransmit only packets whose ACK is missing  
            for (int i \= base;  
                 i \< min(base \+ windowSize, totalPackets);  
                 i\++) {

                if (\!acked\[i\]) {

                    string msg \= "DATA\|" \+ to\_string(i) \+  
                                 "\|" \+ to\_string(totalPackets) \+  
                                 "\|Message-" \+ to\_string(i);

                    sendto(sock, msg.c\_str(), msg.length(), 0,  
                           (sockaddr\*)&receiver, sizeof(receiver));

                    cout \<\< "Retransmitted packet "  
                         \<\< i \<\< endl;  
                }  
            }  
        }

        else if (activity \> 0) {

            char buffer\[256\] \= {};

            sockaddr\_in sender{};  
            int len \= sizeof(sender);

            int n \= recvfrom(sock, buffer, sizeof(buffer) \- 1,  
                             0, (sockaddr\*)&sender, &len);

            if (n \> 0) {

                buffer\[n\] \= '\\0';

                string ackMsg(buffer);

                if (ackMsg.find("ACK\|") \== 0) {

                    int ack \= stoi(ackMsg.substr(4));

                    cout \<\< "Received individual ACK "  
                         \<\< ack \<\< endl;

                    if (ack \>= base && ack \< totalPackets &&  
                        sent\[ack\]) {

                        acked\[ack\] \= true;  
                    }

                    // Slide window only when consecutive  
                    // packets have been acknowledged  
                    while (base \< totalPackets &&  
                           acked\[base\]) {

                        base\++;  
                    }  
                }  
            }  
        }

        else {

            cout \<\< "Select failed: "  
                 \<\< WSAGetLastError() \<\< endl;  
        }  
    }

    // Tell receiver transmission is complete  
    string endMsg \= "END";

    sendto(sock, endMsg.c\_str(), endMsg.length(), 0,  
           (sockaddr\*)&receiver, sizeof(receiver));

    cout \<\< "\\nAll packets individually acknowledged\\n";

    closesocket(sock);  
    WSACleanup();

    return 0;  
}

Server  
\#include \<iostream\>  
\#include \<string\>  
\#include \<vector\>  
\#include \<winsock2.h\>  
\#include \<ws2tcpip.h\>

\#pragma comment(lib, "ws2\_32.lib")

using namespace std;

int main() {

    WSADATA wsa;  
    WSAStartup(MAKEWORD(2, 2), &wsa);

    SOCKET sock \= socket(AF\_INET, SOCK\_DGRAM, 0);

    sockaddr\_in server{};  
    server.sin\_family \= AF\_INET;  
    server.sin\_port \= htons(5000);  
    server.sin\_addr.s\_addr \= INADDR\_ANY;

    bind(sock, (sockaddr\*)&server, sizeof(server));

    cout \<\< "Selective Repeat Receiver started on port 5000\\n";

    int windowSize \= 4;

    int base \= 0;

    // Simulate packet 2 loss only once  
    bool droppedPacket2 \= false;

    // Store received packet information  
    bool received\[8\] \= {};

    string dataStore\[8\];

    while (true) {

        char buffer\[1024\] \= {};

        sockaddr\_in client{};  
        int len \= sizeof(client);

        int n \= recvfrom(sock, buffer, sizeof(buffer) \- 1,  
                         0, (sockaddr\*)&client, &len);

        if (n \<= 0)  
            continue;

        buffer\[n\] \= '\\0';

        string msg(buffer);

        if (msg \== "END") {  
            cout \<\< "\\nTransmission complete\\n";  
            break;  
        }

        // Extract packet information  
        int firstSeparator \= msg.find('\|');  
        int secondSeparator \= msg.find('\|', firstSeparator \+ 1);  
        int thirdSeparator \= msg.find('\|', secondSeparator \+ 1);

        if (firstSeparator \== string::npos \|\|  
            secondSeparator \== string::npos \|\|  
            thirdSeparator \== string::npos)  
            continue;

        string type \= msg.substr(0, firstSeparator);

        if (type \!= "DATA")  
            continue;

        int seq \= stoi(msg.substr(  
            firstSeparator \+ 1,  
            secondSeparator \- firstSeparator \- 1));

        int total \= stoi(msg.substr(  
            secondSeparator \+ 1,  
            thirdSeparator \- secondSeparator \- 1));

        string payload \= msg.substr(thirdSeparator \+ 1);

        if (seq \< 0 \|\| seq \>= 8 \|\| total \!= 8)  
            continue;

        // Simulate packet 2 loss  
        if (seq \== 2 && \!droppedPacket2) {

            cout \<\< "Packet 2 lost (simulated)\\n";

            droppedPacket2 \= true;  
            continue;  
        }

        // Check whether packet is inside receiver window  
        if (seq \>= base && seq \< base \+ windowSize) {

            if (\!received\[seq\]) {

                received\[seq\] \= true;  
                dataStore\[seq\] \= payload;

                cout \<\< "Received and buffered packet "  
                     \<\< seq \<\< " : " \<\< payload \<\< endl;  
            }  
            else {

                cout \<\< "Duplicate packet "  
                     \<\< seq \<\< " received\\n";  
            }

            // Send individual ACK  
            string ackMsg \= "ACK\|" \+ to\_string(seq);

            sendto(sock, ackMsg.c\_str(), ackMsg.length(), 0,  
                   (sockaddr\*)&client, len);

            cout \<\< "Sent individual ACK "  
                 \<\< seq \<\< endl;

            // Deliver packets in correct order  
            while (base \< 8 && received\[base\]) {

                cout \<\< "Delivered packet "  
                     \<\< base \<\< " to application: "  
                     \<\< dataStore\[base\] \<\< endl;

                base\++;  
            }  
        }

        // Old duplicate packet  
        else if (seq \< base) {

            string ackMsg \= "ACK\|" \+ to\_string(seq);

            sendto(sock, ackMsg.c\_str(), ackMsg.length(), 0,  
                   (sockaddr\*)&client, len);

            cout \<\< "Old packet " \<\< seq  
                 \<\< " received; ACK sent again\\n";  
        }

        else {

            cout \<\< "Packet " \<\< seq  
                 \<\< " outside receiver window\\n";  
        }  
    }

    closesocket(sock);  
    WSACleanup();

    return 0;  
}

Berkeley Sockets-

**TCP→**  
Server:  
socket() → bind() → listen() → accept() → send()/recv() → close()

Client:  
socket() → connect() → send()/recv() → close()

### **UDP→**

**Server:**

```
socket() → bind() → recvfrom() → sendto() → close()
```

**Client:**

```
socket() → sendto() → recvfrom() → close()
```

Accept →   
accept(sock,null,null) : if u dont wanna store the client ip/port  
Or else create the client sock addr and pass that and size into this

File transfer client →  
while(file.read(buffer,sizeof(buffer)) \|\| file.gcount()\>0){  
         
    }

means read up to 1024 bytes from the file and store them in `buffer`. OR `gcount()` returns the actual number of characters read during the last read operation. 

![][image10]

If an error occurs, `sent` stores `SOCKET_ERROR`, which is a predefined constant equal to `-1`.

char buffer\[1024\]\={0};  
    while(file.read(buffer,sizeof(buffer)) \|\| file.gcount()\>0){  
        int byread\=file.gcount();

        int ttl\=0;  
        while(ttl\<byread){  
            int n\=send(s,buffer\+ttl,byread\-ttl,0);  
            if(n\==SOCKET\_ERROR){  
                cout\<\<"send failed\\n";  
                closesocket(s);  
                WSACleanup();  
                return 1;  
            }  
            cout\<\<"data sent\\n";  
            ttl\+=n;  
        }  
    }

`shutdown(s, SD_SEND)` is used to **stop sending data through a socket while keeping the socket open for receiving data.**   
`SD` stands for **Shutdown Direction**.   
`shutdown(c, SD_BOTH);` is used to **stop communication on a socket in both directions**. 

Remember this for your viva:  
TCP → Additional socket for communication  
UDP → Additional address structure for identifying the peer

**TCP:** The connection already identifies the client, so we don't need to specify its address repeatedly.

**UDP:** Every datagram is independent, so we specify the sender or receiver address using `sockaddr_in` and its length.

TCP  
Client →  
\#include\<bits/stdc++.h\>  
\#include\<winsock2.h\>  
\#include\<thread\>  
\#pragma comment(lib,"ws2\_32.lib")  
using namespace std;

SOCKET c;  
void recMsg(){  
    char buffer\[1024\];  
    while(1){  
        int n\=recv(c,buffer,sizeof(buffer)\-1,0);

        if(n\<=0){  
            cout\<\<"server disconnected\\n";  
            break;  
        }

        buffer\[n\]\='\\0';

        cout\<\<"server:"\<\<buffer\<\<endl;  
        cout\<\<"you:";  
        cout.flush();  
    }  
}

int main(){  
    WSADATA wsa;  
    WSAStartup(MAKEWORD(2, 2), &wsa);

    c\=socket(AF\_INET,SOCK\_STREAM,0);

    sockaddr\_in sa{};  
    sa.sin\_family\=AF\_INET;  
    sa.sin\_port\=htons(5000);  
    sa.sin\_addr.s\_addr\=inet\_addr("127.0.0.1");

    if(connect(c,(sockaddr\*)&sa,sizeof(sa))\==SOCKET\_ERROR){  
        cout\<\<"connection failed\\n";  
        closesocket(c);  
        WSACleanup();  
        return 1;  
    }

    cout\<\<"connection established\\n";

    thread rec(recMsg);

    string msg;  
    while(1){  
        cout\<\<"you:";  
        getline(cin,msg);  
         
        if(msg\=="exit") break;

        msg\+='\\n';

        send(c,msg.c\_str(),msg.size(),0);  
    }

    shutdown(c,SD\_BOTH);

    rec.join();

    closesocket(c);  
    WSACleanup();

    return 0;  
}

Server →  
\#include\<bits/stdc++.h\>  
\#include\<winsock2.h\>  
\#include\<thread\>  
\#pragma comment(lib,"ws2\_32.lib")  
using namespace std;

SOCKET s,c;  
void recMsg(){  
    char buffer\[1024\];  
    while(1){  
        int n\=recv(c,buffer,sizeof(buffer)\-1,0);

        if(n\<=0){  
            cout\<\<"server disconnected\\n";  
            break;  
        }

        buffer\[n\]\='\\0';

        cout\<\<"server:"\<\<buffer\<\<endl;  
        cout\<\<"you:";  
        cout.flush();  
    }  
}

int main(){  
    WSADATA wsa;  
    WSAStartup(MAKEWORD(2, 2), &wsa);

    s\=socket(AF\_INET,SOCK\_STREAM,0);

    sockaddr\_in sa{};  
    sa.sin\_family\=AF\_INET;  
    sa.sin\_port\=htons(5000);  
    sa.sin\_addr.s\_addr\=inet\_addr("127.0.0.1");

    bind(s,(sockaddr\*)&sa,sizeof(sa));  
    listen(s,5);  
    cout\<\<"waiting for the connection\\n";

    c\=accept(s,NULL,NULL);  
    cout\<\<"connected to the client\\n";

    thread rec(recMsg);

    string msg;  
    while(1){  
        cout\<\<"you:";  
        getline(cin,msg);  
         
        if(msg\=="exit") break;

        msg\+='\\n';

        send(c,msg.c\_str(),msg.size(),0);  
    }

    shutdown(c,SD\_BOTH);

    rec.join();

    closesocket(c),closesocket(s);  
    WSACleanup();

    return 0;  
}

To run →  
g++ \-std=c++17 s.cpp \-o s.exe \-lws2\_32  
g++ \-std=c++17 c.cpp \-o c.exe \-lws2\_32

UDP  
Client →

\#include\<bits/stdc++.h\>  
\#include\<winsock2.h\>  
\#include\<thread\>  
\#pragma comment(lib,"ws2\_32.lib")  
using namespace std;

SOCKET c;  
sockaddr\_in sa;

void recMsg(){  
    char buffer\[1024\];

    while(1){  
        int n\=recvfrom(c,buffer,sizeof(buffer)\-1,0,NULL,NULL);

        if(n\<=0){  
            cout\<\<"server disconnected\\n";  
            break;  
        }

        buffer\[n\]\='\\0';

        cout\<\<"server:"\<\<buffer\<\<endl;  
        cout\<\<"you:";  
        cout.flush();  
    }  
}

int main(){

    WSADATA wsa;  
    WSAStartup(MAKEWORD(2,2),&wsa);

    c\=socket(AF\_INET,SOCK\_DGRAM,0);

    sa\={};  
    sa.sin\_family\=AF\_INET;  
    sa.sin\_port\=htons(5000);  
    sa.sin\_addr.s\_addr\=inet\_addr("127.0.0.1");

    cout\<\<"connection established\\n";

    thread rec(recMsg);

    string msg;

    while(1){  
        cout\<\<"you:";  
        getline(cin,msg);

        if(msg\=="exit") break;

        msg\+='\\n';

        sendto(c,msg.c\_str(),msg.size(),0,  
               (sockaddr\*)&sa,sizeof(sa));  
    }

    closesocket(c);

    rec.join();

    WSACleanup();

    return 0;  
}

Server →

\#include\<bits/stdc++.h\>  
\#include\<winsock2.h\>  
\#include\<thread\>  
\#pragma comment(lib,"ws2\_32.lib")  
using namespace std;

SOCKET s;  
sockaddr\_in sa,clientAddr;  
int clientLen\=sizeof(clientAddr);

void recMsg(){  
    char buffer\[1024\];

    while(1){  
        int n\=recvfrom(s,buffer,sizeof(buffer)\-1,0,  
                       (sockaddr\*)&clientAddr,&clientLen);

        if(n\<=0){  
            cout\<\<"client disconnected\\n";  
            break;  
        }

        buffer\[n\]\='\\0';

        cout\<\<"client:"\<\<buffer\<\<endl;  
        cout\<\<"you:";  
        cout.flush();  
    }  
}

int main(){

    WSADATA wsa;  
    WSAStartup(MAKEWORD(2,2),&wsa);

    s\=socket(AF\_INET,SOCK\_DGRAM,0);

    sa\={};  
    sa.sin\_family\=AF\_INET;  
    sa.sin\_port\=htons(5000);  
    sa.sin\_addr.s\_addr\=INADDR\_ANY;

    if(bind(s,(sockaddr\*)&sa,sizeof(sa))\==SOCKET\_ERROR){  
        cout\<\<"bind failed\\n";  
        closesocket(s);  
        WSACleanup();  
        return 1;  
    }

    cout\<\<"waiting for the client\\n";

    thread rec(recMsg);

    string msg;

    while(1){  
        cout\<\<"you:";  
        getline(cin,msg);

        if(msg\=="exit") break;

        msg\+='\\n';

        sendto(s,msg.c\_str(),msg.size(),0,  
               (sockaddr\*)&clientAddr,clientLen);  
    }

    closesocket(s);

    rec.join();

    WSACleanup();

    return 0;  
}

### **Purpose of Multithreading in Client-Server Communication**

Multithreading allows a program to perform multiple tasks simultaneously using separate threads.

In a chat application:

* **Main thread:** Takes user input and sends messages.  
* **Receive thread:** Continuously receives incoming messages from the other device.

**Why is it needed?**

Without multithreading, the program may get stuck waiting for a message to arrive and won't allow the user to type and send messages at the same time.

With multithreading, sending and receiving happen independently, allowing **two-way communication simultaneously**.

![][image11]

`cout.flush();` forces the output buffer to display immediately on the screen.   
It ensures that the `you:` prompt appears immediately, without waiting for the buffer to fill   
\#include \<bits/stdc++.h\>  
\#include \<winsock2.h\>  
\#include \<ws2tcpip.h\>  
\#pragma comment(lib,"ws2\_32.lib")  
using namespace std;

string lower(string s){  
    transform(s.begin(),s.end(),s.begin(),  
        \[\](unsigned char c){return tolower(c);});  
    return s;  
}

bool sendAll(SOCKET s,const string& data){  
    int sent\=0;  
    while(sent\<(int)data.size()){  
        int n\=send(s,data.c\_str()\+sent,(int)data.size()\-sent,0);  
        if(n\<=0) return false;  
        sent\+=n;  
    }  
    return true;  
}

int main(){  
    WSADATA wsa;  
    SOCKET serverSocket,clientSocket;  
    sockaddr\_in serverAddr{};

    WSAStartup(MAKEWORD(2,2),&wsa);  
    serverSocket\=socket(AF\_INET,SOCK\_STREAM,IPPROTO\_TCP);

    if(serverSocket\==INVALID\_SOCKET){  
        cout\<\<"Socket creation failed\\n";  
        WSACleanup();  
        return 1;  
    }

    serverAddr.sin\_family\=AF\_INET;  
    serverAddr.sin\_addr.s\_addr\=INADDR\_ANY;  
    serverAddr.sin\_port\=htons(8080);

    if(bind(serverSocket,(sockaddr\*)&serverAddr,sizeof(serverAddr))\==SOCKET\_ERROR){  
        cout\<\<"Bind failed\\n";  
        closesocket(serverSocket);  
        WSACleanup();  
        return 1;  
    }

    if(listen(serverSocket,5)\==SOCKET\_ERROR){  
        cout\<\<"Listen failed\\n";  
        closesocket(serverSocket);  
        WSACleanup();  
        return 1;  
    }

    cout\<\<"HTTP server running on port 8080\\n";

    while(true){  
        clientSocket\=accept(serverSocket,nullptr,nullptr);  
        if(clientSocket\==INVALID\_SOCKET) continue;

        cout\<\<"\\nNew TCP connection accepted\\n";  
        int requestNo\=0;

        while(true){  
            string request;  
            char buffer\[2048\];  
            bool disconnected\=false;

            while(request.find("\\r\\n\\r\\n")\==string::npos){  
                fd\_set readfds;  
                FD\_ZERO(&readfds);  
                FD\_SET(clientSocket,&readfds);

                timeval ti;  
                ti.tv\_sec\=5;  
                ti.tv\_usec\=0;

                int ready\=select(0,&readfds,nullptr,nullptr,&ti);

                if(ready\==0){  
                    cout\<\<"Timeout\! No request received.\\n";  
                    disconnected\=true;  
                    break;  
                }

                if(ready\==SOCKET\_ERROR){  
                    cout\<\<"Select failed\\n";  
                    disconnected\=true;  
                    break;  
                }

                int n\=recv(clientSocket,buffer,sizeof(buffer),0);  
                if(n\<=0){  
                    disconnected\=true;  
                    break;  
                }  
                request.append(buffer,n);  
            }

            if(disconnected) break;

            requestNo\++;  
            istringstream input(request);  
            string method,path,version;  
            input\>\>method\>\>path\>\>version;

            cout\<\<"\\nRequest \#"\<\<requestNo\<\<endl;  
            cout\<\<"Method: "\<\<method\<\<endl;  
            cout\<\<"Path: "\<\<path\<\<endl;  
            cout\<\<"Version: "\<\<version\<\<endl;

            string headers\=lower(request);  
            bool keepAlive\=false;

            if(version\=="HTTP/1.1")  
                keepAlive\=true;

   
// HTTP/1.0 uses non-persistent connections by default.  
 //However, if the client explicitly requests Connection: keep-alive, we enable persistence.

            if(version\=="HTTP/1.0" &&  
               headers.find("connection: keep-alive")\!=string::npos)  
                keepAlive\=true;

            if(headers.find("connection: close")\!=string::npos)  
                keepAlive\=false;

            cout\<\<"Connection: "\<\<(keepAlive?"KEEP-ALIVE":"CLOSE")\<\<endl;

            int status\=200;  
            string reason\="OK",body,extraHeaders;

            if(version\!="HTTP/1.0" && version\!="HTTP/1.1"){  
                status\=505;  
                reason\="HTTP Version Not Supported";  
                body\="\<h1\>505 HTTP Version Not Supported\</h1\>";  
                keepAlive\=false;  
            }  
            else if(method\!="GET"){  
                status\=405;  
                reason\="Method Not Allowed";  
                body\="\<h1\>405 Method Not Allowed\</h1\>";  
            }  
            else if(path\=="/"){  
                body\="\<h1\>HTTP Server Demo\</h1\>"  
                     "\<p\>200 OK\</p\>"  
                     "\<p\>Protocol: "\+version\+"\</p\>"  
                     "\<p\>Connection: "\+  
                     string(keepAlive?"Persistent":"Non-Persistent")\+  
                     "\</p\>\<p\>Try /missing or /redirect\</p\>";  
            }  
            else if(path\=="/redirect"){  
                status\=301;  
                reason\="Moved Permanently";  
                body\="\<h1\>301 Redirecting...\</h1\>";  
                extraHeaders\="Location: /\\r\\n";  
            }  
            else{  
                status\=404;  
                reason\="Not Found";  
                body\="\<h1\>404 Page Not Found\</h1\>";  
            }

            string response\=version\+" "\+to\_string(status)\+" "\+reason\+"\\r\\n"  
                "Content-Type: text/html; charset=UTF-8\\r\\n"  
                "Content-Length: "\+to\_string(body.size())\+"\\r\\n"  
                \+extraHeaders;

            if(keepAlive){  
                response\+="Connection: keep-alive\\r\\n";  
                response\+="Keep-Alive: timeout=5\\r\\n";  
            }  
            else{  
                response\+="Connection: close\\r\\n";  
            }

            response\+="\\r\\n"\+body;

            if(\!sendAll(clientSocket,response)) break;  
            if(\!keepAlive) break;  
        }

        cout\<\<"TCP connection closed\\n";  
        closesocket(clientSocket);  
    }

    closesocket(serverSocket);  
    WSACleanup();  
    return 0;  
}

To run   
g++ c.cpp \-o c.exe \-lws2\_32                
.\\c.exe  

* `http://localhost:8080/` → 200 OK  
* `http://localhost:8080/redirect` → 301 Redirect  
* `http://localhost:8080/abc` → 404 Not Found

### **Test HTTP/1.0 and HTTP/1.1 using terminal**

Open a **second terminal** (keep the server running in the first one).

```
curl.exe --http1.0 -v http://localhost:8080/
```

```
curl.exe --http1.1 -v http://localhost:8080/
```

	

why:

* `\r\n` \= end of one header line.  
* Another `\r\n` immediately after it \= blank line, indicating the end of all headers.

For example, an HTTP request looks like:

```
GET / HTTP/1.1\r\n
Host: localhost:8080\r\n
Connection: keep-alive\r\n
\r\n
```

Now, consider this condition:

```
while(request.find("\r\n\r\n")==string::npos)
```

*   
  `find()` searches for `\r\n\r\n` in the received data.  
* `string::npos` means the sequence was not found.  
* So, the loop continues receiving data until the blank line marking the end of headers arrives.

[https\://shorturl.at/2GhAK](https://shorturl.at/2GhAK)

[image1]: <data:image/png;base64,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>

[image2]: <data:image/png;base64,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>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnAAAAHBCAYAAADpbYbuAACAAElEQVR4XuydB2BUxdqG1Wu7F1EpIqAiIILYwPpbrxURBEQQAREFRRGlSJcuRTqhhd47SWghlBBCCCGEJJSEEghJSK9kN7239/++ObvJZndDkayXyDf6sGdn5syZUzbz7Jwzs3fccccdEARBEARBEKoMAXdYiRQEQRAEQRBuXUTgBEEQBEEQqhgicIIgCIIgCFUMEThBEARBEIQqhgicIAiCIAhCFUMEThAEQRAEoYohAicIgiAIglDFEIETBEEQBEGoYojACYIgCIIgVDFE4ARBEARBEKoYInCCIAiCIAhVDBE4QRAEQRCEKoYInCAIgiAIQhVDBE4QBOGvcy8erl0f9WvfbSVNEATBZojACdfPbHt72M+agDdaNLZIuzmeRa9RMzGhZwc0tkgTrk49zF1ojzmTBuBNizTBttyHpi99jwXrd2DH5tlW0gVBEGzGXxO417oPx7rt7vA/eQoBAQE4dfwINk77GDWrW+b9u2jeeXhpfU77eWPbgmF4udFDFvmul2c++Bm+/lp5jP/Rw3BYONIi3+1EpF4PfYQ/un/2ukXazfERlntdhr/9WLxukSZcnWcQl6xHVMAO9LBIqzzea7cInqe1z4L7yuFoZCVP1eFzLN17rPSzrTh9Cu47V+Pfd5vnvRo10KbbTlzW0edCn2wlXRAEwWbcqMDVRFSiDrqkePi5rMO03wfhh169MHzcFIz59XU8VE3L81l3F+gjXfGtxfq24ius2rMbX7ZqjXZd+mDygt0Ijec/qlFW8lbEv1C7SVvY7TiBxGTaxyvxWG43BePHjsW4sRMwe+lGeAUetbJe1aFeg5XQxx7HmMfrWKSVo2Y9OnZ6RLqOKRdfNQVOK1uvT1TlW6bbkIk71HHs/OEzlml/iQnQJ1zAys4fonpp3N8jcIdD6dwnJCJep0NyQjiWDvvMIk/VoQd2BEThxK4VGPJtL/T6tg+GTZyLfccv0T4GYlqr2lbWqWS+GYuA6EQkx122TBMEQbg2Nyhwdd/BFWqQYi8cxoCnauNu83TF/0LgHsezzzYsff9AnZex+HiUajwt81rnrv/UxFfTXBBOgqrXJ8Fz7Ug8cE9Z+t0P1MSL77xrsV5VQgROBO6vEk/7EeW7Fx4h0dDrkuC/dbxFnqqDJnDuswbiGUPcnXffhw96jVHn69jKHlbWqWRE4ARBuDluUODqv4sk+gMXc9ENPzSzkt5xGrwDzuJSSDz0yfEI5VsT/gcxvc1beIDSG77cDYud3HFK3Yo5DV/3bahWKklPodeoTfCjtO4NX8ZQ+23wP3Va5RvS7rkburVxf+36mOAeYiJw/8HbX4+B+/GT8PPYapGfqVW/J/ZfSlLrRB+egRceut8iTzlqvohv/1hRdov1iCsWDGuHeob0h+vUx6qDnHYc636pi20ex7X99vfGqrFdS/PV/WUdjnMZB1ehfp1XcPykVp73wS345f265bb5n8eew08zNsLL9zRO+R3FlnmD8OyD/y6X5+E3vsdSJ1d1O/m0nw+2LR6Al7/pBccjfjh7LoYa30REnDuLgNN+2DSqF54y269O0x0RcPasOg7J8RHavrlvQpu3njIRuI5oN2wVvP0DcPzIPsz5/oVyZdxTrQa6jV0F92P+hlvax65xO9tS4P513wP4oMdYw7USYLm/HQdgr88JKvsIRvX+Aq5HT5TmWzPha9Sodg8+6LAKRwOCEZOYTPujQ1I0789uDDLZdt33vy095gEn/XHQcYFJvR7AW22m4yDt5xDap45jVsHzuLZPJ4+64nHV42zJU2+1wSZ3yhcRp45jSPB5tY7j9E6leUbYO+EoXY/G68d7vwMeslKWovFbGLXxIE4HRND5u4KYkGCcoXWOOE7D2yYC90ujlzF26S6cOBUAT6fF6PhyQ/zLtJx672Psit1l+0vX4os1rWzPgha0HzE4Mr0rfl7jqfYp8byrRb5//bs6Pvl1Jna4+1JdtW3M6/sWHrzPmOchvN5hEF2bWtrJ40ex265f6fp13++D5S7eOHlKS5/y4/uoYVL+v6s3L72m+O/Csf0b8eObz1HaPWjYojPmbHaFj7+2ruuqiahT4wGLOmpYChzT/KMv1b4F7BhnUifL6+PL/6tnSC+7Pvi6UnGm12X/r+i61M6x/xEXTPvmNfWlcPrO4wgIjUCSjr4s6pK187+uv5V6CoIgVMgNCtwdDRCVRH90khPgv2s2Wr/eGDWqm4jOl3NwOiQUkVEJKk9ESAhCgo5hbvt3SeDux8kokoLEOISHBiM45DJiqWHdPuoF/Eet/wwGznJXjZHbZn/ExEXj8uUIxMSTVMWcxPRPn7JSH3Puxv0P1EDzl/rj6GU9rsQHGOKfRr+p+xB7RQ9dvPVvvI8N2oMoFpTki1jfwfgH2gp33oVaL7bF4oPncUVHDWdEBCKiYpGkbrvGwWP5cNxJ+WrWawCXC3wbl+KcDiGS8kXGJkCnYzEKx6oR2i2ox0e5Ipa3G0yC4kdlhUciXgkHiXLQHvR+XROWhxu1wmKPYCRTAx4bEYbw6HhaJtn0WoSPH/yXytNhvCPCaB+5UUig4xcZHYsQ34VoO/RH7D5xDmFhcar3JCoslKTiHLb/8SOeNtu/Lna7ERIapglcQhRC6BwGHduOdu8+rQlc1HlqsAIRFR2DiMuXoeO4xEBM/6yssZx7OEyJRlxUOIKDg3E5Kg5hnsvxQoPqlsdTYSlw3FsYRPsRGhqC0LBwxBmOSZjLKG0dYw9GfBSOH96J6PBQRETHqfPAPaiBW/uiVadNOEXXWVyStm5SfAztz0EMo/XvvLcW2g5ajODYK0iIjUJ4hHat6Uj0hrR7BffedSdtpzo+7LwSFxL0cJzpgeiEODo/EYiKSUAylbdpaHs8dO9dFvvz9LvtsP1YEEKiE9R2I+l88XHcbdcFd9x1Lxq2GawJZUKsoTztXG4Y0gF17rMs744m72LCtmP0meHer2TERUYglMo74TIH7xoELo4+I0fcLiA2JhKXIyifPhnBB2ehae3/aGXQdg9cjKXrLwkxEaEIvkSf07gkHN86Dq83uNdymyb8p+tS6ML9MKrta7jvpUk4mUTnPCkMD99VPt8k5yD1BU93JRGxUVTH0HB4L+uEOtVJ7h5qgC4zdyMsXo/4GDredO3wfl85sVKt+8GvC3AxNkk9nhERegmXaN3khEg40JedJ+6lc1H9ecw4HI1EOlchdE1dCr2MmMizWN75Q9R/9mcc5C9fat/CEHwxGAlnd+OJejUt9kXDisDR5/r51t+q8+Wz+vurXh/xQR4W14def1Irp/S6jMUZbw/al3BEq/X06u/Y1E8aYO7+MwiJjFHnnM8nXxunHQZbqacgCEKF3KjA3YEFe/wQn8x/sPRIuByA7csm4FFjT0TNRmj5+gcYMNoN+kh3DH79Vbz6ags0rPUgqr/QB1diLsLRfhRav/k8nnvtU4y030VCcAyDmvL6ZQIX7LMH0wd/h48+bI/vh09Xf/zi/BaV+7Zszn3/robu3X/FhMXbEBiWgJiQU9g4pach/T48+343TLVbgLnTf7dYl3l57Wm1T/owd7SrX/EzMPdUewT95nohmuqZHBWA7h3bo+PXfTFxgyeiOC7mPKrfbSpwRPwldPm8Pbr0nQbvoFjVuJ53na7KKxU4WjcmcDfaf9YJvy93QURCMnSJUVg75iuwOP+4OZCEMQHn961F/47vom2/aXA7E03HJgkHZn2EB6kxOUMNh+5KAk65bsT4X3rii2/7YchvXfHCi3Xx7MuvoHX7TdDH+pNstcKrr72CZ56si/vM9q9Go2fx6oetNfE4NB2v0jl8peUzqPngfZrAUaOTGOqLBeN+QfuPWiEgIlHlDXT6HY9yGfc3VPJ20XM7RnVvjeebP49PvxlJ9YzFsZkfWBxPDUuBq1NvOtY7LcVbb76ON99ti4nLDiIykY/TWW0dQ0Op1+mQGB6Abz57G+17DMDiLUcRzYKRHIyHazfFS6/3wiYSY5a601sX0v48j3p33ING7/WDyzk+fskY0bc72nToiD6DJ2I3NezhRxfjzUdYNssa6JjgE1j1x6/o0KY9uvYZgXXHw5Bwbgda1a1hsT/3PVgTz7R8Ba/OOaCOzbCfOqjj+GyjGiTi72GByzlEn/fE/OF9DeUNwXyXAFy57I0RbzxiUd4d9z+IBs1bUBl20CcEY9PwH/EuldfyuUb0xUgTOHXMSWQnfN8JH3bogViWg6QgLP6v9mWk+pNvI4lkIfDAbPRu9zaeb/k2vhy4DMnRgZjW823851/m58RIPfTf5IuQIyvwyQsP0vtG+NMzRu1Xk1om4nd/AyVviVEXsHvFdPz6dTu8+fZnGPh1S1S//w78X581COLnUpMiMKTPV2jd6iN89f1vmDryO/AXr1103HXJ4XCdMxTt3mqBF99qjRiSpejAHfjmnSfw1O/bVfmLx/bA/z3XHC3eboVevw7G1y81x6Dd/IUjGRG+6/BL53fx/DPPYuSwvqjxUDUr+8OYCVy12mj8cmuMWeKpxHRRjzpXvT6SKc78+jAXOBb02GA/dHinDXqNmAFPviuh5y8gg9Dw+Zfw6rCFuBCTpHq5+dpo+Uz53nZBEIRrcOMCx9xFDUqjF98jAXNGeMIVJCeGY//cnqj1APcEWXsG7l0s8QxDUkwELpwx3I5gLlxSf9S8lrNolQncD4+b9kLcCe9Q7kFJxqbfLOti5L5q1TFo/HSs3rgHgZdIZJKTEHv5tEW+imi+3iBwIVcXuHpPLMU5bhxj/DDmqfLPkjWb46UamSfqPlyuB+7ghLLew39P3qW2k3DBXb0v64Hbj+fq1TLka4WVR02e2xq7TfX4sJwZb8cFBJzH5agEJbfq+adX26hyfdb+iPut1FvVvTKegYsOwPCOb+PeO7W43+Z4KKGPCtiO7vT+3f4zoCOZiAg9W3aeA86q+usjXNHTfFsKS4FTg0qefBPrt2zDfk9/nDkfgoQr3LtmuC1e2tMRjrmDW5eV9dh/MXnnWfWs5osmZZd7Bo72r5vzOXXsog+U38eH6zZT15rX7Cdg2kDPbKb1cpbla6oa6aN2nM98fwxYPANXE2270WeGrp+epbcVNe58+FF1jJKPzrQsp5SKn4GLCXLFD0+UfW7W+Gu3b0+salC63dLHGkzgPEF7uqNeBbdSPxo4G2FxyRj79eOqZ5njajX6BK6X9PBf0q4039u/TqfP91lM6lWt/G1bxe/wZclMDMa6bz622AafDz4Xxlv2RrQvihFw6f4Z6jQfBX8S+JjLwfA5sAUTepbdXm02Yr/qPeeBR2HnTmLPumtN6aEJnPq8m5AccwlP1/vPNa8Ph4Aki+vDXODKXZd30t/EXnsRwduJNNx6lmfgBEG4Of6awJnCz62oxjnqGEY0ZjGwJnDdsO10FH07D0eQWQPCaM8GlQmc+cPYHsH8jTYZ20ZZbt8a91NjOMrhNBKpoXzPSro1Hh/vph7U1iefx+pPG1qkG3lsyF5Ec76Le9HM7BbN42M0GWtA8WUCFwvXUY+X5TM06hYCd8FFraflKy8dXZZqzx3pkuJw6aKpGGkc27sUQ9/vpPLsmlz+mThTKkXgzAYxGM+Z8SH6bmMWKnkOv2R5ngO816GT+bYU5gL3Hzz7ywoERlGDHXkZl4Iv4GJwBQJHDeCsQR+VlXXPGxi/7KQSaa0sS4F7oM5jWHyMbzPqcWpts3J1ebDO4ypeE5+yBnqCWZ21fDr4LbkBgXugDjotOoYEivu3ed7qdZDIx/fkCstySqlY4MwHMaw8zj29epxc3aB0u/orcbhgfk6Ig6s7oM7D5tvi28yvYuxSX61e1jjvgPcNItp9tD3iL3tj0MeW5dzx5VKEc/7Ik/iu3f9ZpPP54PKuxIZY1C0g4ChWdfgAD1O+Wh3GlT46oKdr7Mz+hWjTshb+Va0GOo3fAN9zYYilL5TqczCtMxpUKy/dZWgCF+ixHfOmTMVUYnCP99G0fll9rnZ9rPKNtbg+LASu3HWp/U2MUMdABE4QhErh5gWOCVV/0C9j5w/1YV3g3sCiQ6HwWzkar1Y4V1yZwPV6xDT+XgTGcPnBmGetcbBKxQ1vRTzywlB4RRmeszr8J15+zPDskBn1WizHeX7OLPYExr/0aLm0t5f4qZ6fx+tUr1SBqzF6u5Lk+PP70P39xqU9IaY8+MZnqlyfVb3woJV0Vfe/QeDe+GUaiXogRne9xjbKYSZwjfrTuaBtJUbh+y8/UrcKX/2wM9wvaM+UqXUMDaAuPhwLh7QtLevfLT7BkqMhqvfEtGxTgburRj302XVe6708WH40ZY16b1PeeBwcw+es7Dqa2qB8nWvX/4TyhWP794+Viy+HucD9qyba9nFGuMU1fgfurlFXneMYN8Mzflb5iwJn2K4+dA8+r2DghSV34vF3umBXoEFkTp0qx9kg7j0Pw5ru2rX98aDZSIoOwsRvrRyPpybjFEtXYjBW/2DZA8fng89FmEt/w/OwFdP2u8GYucwF56Pps5ocC+8lfQxp96Huc+/jxxF/YtU+f+jjg7CkdUXPslp5Bs6Ea10fu85fsbg+ROAEQfibuUGBq9cUHzxj+VyJ9gwX/XF+n/9gWhO4B9F3rQ+iA53x8zuNcY95uYoygZvd63VUM8Tf80Ad7VZKqAu+qKDxafTCi6WjOtU61R7BL/M8EUPrXe9UJvc+1BAD1x5HLG8rOQpeG6aWez7svloN0K7PTyRmreAcxN/y43F65c9lZTT7HA7n+DmXeNR54F+VKnB3vDUdZ7leCWHYNO5LPPRvKw+613oTSdRIRgfuxw9vN7J4to35OwTuwU+HQJcUA+cFP6BxDStlW8VM4HosNwyYOKVNVfOv/+CtHtNwmhttM4HjwTKe6wy3Rinfq93+hG8EjyZOKlc2vz+5coIWdy9do0OdEckiHl3+Nvv7Axzo2j2GYS35GJU10K7TPkNNk3wfDNtP+Y5iUFMrz6wZMRc4+jLyWtth8AtPxt7xn+Exk7y1P+gPnrdw77AWluWU8hcF7o778Vb7SdDrwuHQ/201ItyybDPuqY5WA1biEj93SKL25ptvlqNVn2Gq/IBtI9GE8tf+dDD0V+Lhvn4smj9m/jfiOWw4o52Ti/vmWW7r/lqIYsEL98Yv71g+U2hBtYbo5HxBbT/62GKL9BottWc4/ZbxvltZ/xoCd63rI4SOifn1IQInCMLfzA0KXLMPEHrxLDz2OGCJ3VRMtVsChz3e6o9lUqATPqr7MOV7GJ92c1ISdGjxWAwf+juGvP0a6nw0Td32CDt1CItG9kabz9qgQ7dv4e441VB+mcBFnPHG4vE/4vMOvTBji5f6w+89v5VVKWG6z3dB4NF9+LZbV/QdORXr9x5HZDxLVpLhVtW1pxHhUWgN3+qMbX5h2vNmyYk4dmAfdm3bgV07duPYibOIiAnAXdVqoctsNzVgQZcYjZF9+6Dv0JnY7ndJCVRi8BHcdafpIIZKELi7H8IUd+4J0SEx5jzcNkyn49eZtjsVW/Y5Y1pHXudeBMUkqefPQgO8sH727xg82R5rVo7Cey20bdd9Yj414rE4vXUWfun9Gyb80M1iGhFFjbqqjslRp7F0zC8YOnoC3nnNdBqRigXujvteVPVMig7GoS0z0fvLDmjTvgPWOjtgat2KxNFM4Nrba726ybHo2qk9vho0H0fPx2q3zswFTq/deuvVqQO+/31JWb4Lhmkd7ngd9oe0KWViLxzH2JULMeiOu/Dk2120B+eprhtmj0SP7/tiypLt6hieXN8LDR5iSS5roBMjL8JxHuX78mv8bu+MoNgrCHQaigYPX2UE5/CtaruH1s9Er0FzMGdsJ9zT8C38ues0HZ9LcFtvhx+/6YOhk5bhYFAM4vw34IUGV5tuZaiaBubiwQ34rfdAzJ41ptw0IhULHH1Bea611osbcR5OdJy//bKN+gxu3LgMH79pOcL7PpL4UXuCtNGT5x0s0u+s+X/q1mpssDv6vklx9zXQzkVCFE4edMC0Yd/i806/YMWEj1GTvng9028zgpO059QWThqK7+izP2rmSrhv/lN99jwNj0lEBB3C4nG/ojPVbcK8VdiydDDeanwHOk3ZBLdN8/Da2/9Fq29GYlcQC2Eyzm3/DtOcvLB6+jB81eY1PP9eK/QZuxoswzt/s9IbqLiGwF3j+tDR59L8+rhhgfvydwRE8mj9JAwdOhFLZxp7EgVBEK6LGxS4O6qh7+BxmG03D/b8u5jMvNl4/zmz0Yz3P4o/7Rao9Pkzx6NLiyYqvcl73TFm6lwsNKy7YP5cdH7b+AxRmcANeeoDDBw3S8u3cD5eebI27rKoSxk1XvgI/YZPLq2T3cypGPD1J3ii1n2GPNcehVqOmo3Q9rshWLDQsI9Uz+l/jEC3D14sy1OrGT7/cbiWTnWcPXkkvnqHRwVq6dUeroXfpvL6dhjazqRXoeMA7bhMHaHVvd1Q2HEZU39DrYeNPRfab4Pa289Xvw+qxd2F2k++gt7DJmLOPMq/YAHspo3HgB6tyvU+NmvdG2P+tFN1XzBnKgb1eA+PGXvC/nU/xkzTjv/CuTPxS4d3UNt0v03o1G8M5i9YSHVYiFnjfkGLp2pb/S3UVl1HWPwW5/0PPIPugyZi7nztGuAyBvZsiyf+bTwf5lj+Fup/Gv4XfcdMp/2chylDv0G7T17FiKnzVXlqHZOGcsGk3phrqOvcqWPQ/b0muL/cvIFN0W3gBNjNt8e8mUPxX5Nt1/u/zzHfeJ7pWh7181cm65U10NMeaI4eg/+kY6LlnUUSUtEXClMafvJjadkDOpddP72HavVRabSPf47ud13l/fbHbK2+tM4fA75Eowp+C7X3ODtV9oQfjANj+HPSGgMn0Pom2/2u/etlo8hNqPHxQO1820/HT6/zFzPLPFNm0/lYOA8ju32qehPv+3cDdOg9FNM4Xn0uFqLL6w1xv3GEa7VH8WZHw/FYSNfvjIno1/E1Q3kP4MVPv8WEGfNKz8e0sf3R7rVmqje+0TvdMPrP2aX1njpuED5pofU0f9hjiKqL8fO6cM5sNK5r3gtoypsYMGkORnQt/9mxhrXr49lHjVPm3I/mr/bGVHU8Db27b3bApDnz1eera6tnDfmqocUbv2EWlzF7aGnZNV7/kv4e0j7Nt8OEH9+z2LYgCMJVuFGBsyUVD2IQBAus9nRUNjf+LKUgCIIg/A2IwAlVFBE4QRAE4fZFBE6ooojACYIgCLcvt5LAPYTmr7bGV926lz4HJQgV0rgFOnTpim5fdcarzSuaLuJmuQf1nnwLHbt2R0uLNEEQBEH4n3ErCZwgCIIgCIJwHYjACYIgCIIgVDFE4ARBEARBEKoYInCCIAiCIAhVDBE4QRAEQRCEKoYInCAIgiAIQhVDBE4QBEEQBKGKIQInCIIgCIJQxRCBEwRBEARBqGKIwAmCIAiCIFQxROAEQRAEQRCqGCJwgiAIgiAIVQwROEEQBEEQhCqGCJwgCIIgCEIVQwROEARBEAShiiECJwiCIAiCUMWwncBVr14djzzyCB5//HE0bNgQjRo1Em4hunfvjgULFmDp0qWCIFQhlixZUrq8bNkyLF68GPb29upVEIT/LU2aNLFob21E5QvcAw88oAp/7rnn8Oyzz+KZZ55Bs2bN0LRpU+EWYubMmUhLS0NhYaEgCFWEgoIC5Ofnq1emqKgIOTk5SE1NFQThFoC9x7y9tRGVI3B33XWX6nF7+umn0bJlSzRv3tzcFIVbjBkzZiArKwsSJEioWqG4uBglJSUKDix06enp6guZIAj/W9iDzNtbG3HzAsfixsb51FNPmRcu3MKIwEmQUDWDUd5E4ATh1qPKCNyDDz6I559/Ho0bNzYvWLjFYYHLzMws1xgIgnBrw4F74EzJy8sTgROEW4QqIXDVqlVTt0r5XqyVgoVbnOnTp19fD5yh0VCLBioK5dN5qciAMY3/4/fFJpm12GuV/dcCbcdQB+M2SuO4QSzNV6jFGythhLOWmNTLUF8twZBoWC5RmK5ukq+Et1ekamHYUuna2vHV3hXztopLUwzBmPt60NYz1kH9W75S1oNJmrZoKK+E4boXWq5eLr/hbUXbsVKH8lGGpdII/ke7bswzc934P1VMuXiqseGcmqfdUFDrGK5broc6BozagoahfuqaMmTRtlN2Lspt2lhHxvhevWrHl9fQguE6MuY3ZC0tx5jL5BYqIwInCLcOt7zA3XvvvWqkhTzrVnWZMX0GsjItBa6osAhXkpJwOewyoiKjkEENg9Y4pKKQJaS4kBoQary48SHj0ISDGyeSk6IiFBQVq4etU1L0JIiplCWH0gopjdStqJDSc1BYnIfCAnpfUITMjHSkpqcgj8vlcowVUS1X+aarrDEzbdo0uD4FBfm4cuUKIiLCERkZQfUsoPrlEvm0zWJQFWj/colsiitU73ntvFwd4uMvIyYmDokJeqoX92zQ/uRx/hK1T2q7pf8UEPmGZZYbrnuZoBljtHeUtzgbBfkZiEtOxvmoOARHxiAtJ08rl+oBooSObR69z8/n+vIxZqGjbRfkITUtRcUXU3x2TiZycrPUMh9XXq9YvRqWKb6gsAAFdI74taiQy0cZhlqXHlnTwwhNggroeBWV5KtjV5RL5ycpBpfCQnE5MpLqko5iOnDFBZpocP4iA3SQKZ7qwK8Gz+HrqZgo4rrQ+ef68LVSQHEFxbwtul4M+8+XVBEd1uIi3qcs9YB+CR8H2l4J7wYdn/TMFOQW5KrrsISvQ+6FovgiWs7jB/sN55nX4euLt1+2s9cIaj0+J7m0kMdv6P98pOiSkJPJ50WT2dycbLrGs5DGn4v0HDonhWqfS+h6S0vTISVVh2S9DhlZ2QYpp7K5Plw3vi7omsrNyUU6nddiuhbzVFqJOneFJQWaiPKx4OPE+8aHtkg7ZnzsVDqXa/h8yC1UQbh1uOUFrn79+mqUqdw6rbqUCpxpA05kZmRi+dJlGDp4CCaMGw8P90PYv3cf9rvuQz41ULkkEvkkFdwYc+tUVFCoGtp8Hh1Hy3nUyKSmZuD4MR+EhZ6ntAyKz0E+y0kRNbBF1PhRA5mTXYw0fRY8PQ7Bw9MdGfk5qs+l1CWUHHIrZWhcOQrGfhlTI9EoLMxHdHQkNm5cjzFjRmH8+HEknylUvwySxUzk8mg9biQLaTsF6ZQ/j6SxBPlUfliwL+bMHIuFixZj+7Z9yE6nfcwnwcgtIbkrpn1mOTPWjf9leWM4liSRRI1zsLSx2qkYalwLSYRKSkgECqlxTYnHOidn/DpxLoZNscM+T3/oMkjK6JigKE813hkkRfkkoSw7+SQfhVS/hIRk7NnnhsioWOTlFeLEyUAEBJ5HXr52vAtIHJQ40/EvpPVy83JJcKhBz81GTj6fp6KyA2cw5LK3huNrPIy0zAJUQBKRR8JZXJSJLF0Mdm5YgYFDhmD46LHYsWsPHVeSq3wSC5KKPBKyPNoGv5bQcSrOLVByVypwLPQ8ajI3h4491ZHqxOLB+5dXyNdEsRIy/lKgpD6fpY+Eu4hELZdeKQ9LNMt0bnYuTgb6ITs/S0krl1fM+52Xr12DdE3m0Ybz+brk9QwyaXoNXTXw4WDhLMhCCV2noPPH18v61atwPiCI6kbbo4oEnz8LXXIUDh0+Aq9jZ0hq85X055Nc+x33gvexI1i3cQOOnzipCRzVn4+NGknK+5lXgKDAs9i/2wWZ6al0bRZSnYtpv3JJQvOUdPKxZcHleH7lY8XnnM81y54InCDcmtzSAic9b/8MKhI4vU4P+wULkZSYBC/PIxjy22DMnDED3Xt0Q/ee3bHXdS/WrF2NdevWIvlKMubOscPZM2cxmhr3zzt+gS++7IKQsEisX7MObgecsWevA77s8gV+HzURQZeCsdfNGT/+/D1GDBmP8JBYOG7dik0Om5Cam3VTAqfXJ2POnFnYt48EIyMNKSk6FXf44EH06dUb7b/sitGTp+KA8170/fYHdOncFR27dseJM4H47ec+eOv1lzFp6h9YYL8A2x1c0bXL9+jerScmT5kKH78TBuEx9LGp1pPrYbwhqmkd5+EYtR/cU0JyUcKCRgKZFBuJRWscsemQD+KoAV+4yQXbDx7DiYAzVO+5+KHfILifCsKJs+cx/PdR6PFDP/QbPB7nLl3B3EUOcHE7gY1O7ujZ53f0+XUCAi9GYMUGF/TqOxobHA/gwqVYLFmxAYNHjMGPgwYjLCEBWSxIBpEylTejZKqbd8Y0A9y7w6LN8lmYn4n0xGistbdDjF6H4yQdA34bjl07XPBT777YsGETNm7egu/79EHnTp2QFJOAS2eCMGzQMLRt/wUGDB4GR0cn/Nz3J/T5vjeWLV6EbVu3oO2nbTB82O84e/YiVqxcg296fo0fvu+D4UPH44uOPTBn9jzYzZuO7l9/hd60nX4/D8fX3ftSvD3WblqNsZPH4quundHp8w6YPGECgs4F4Xc6Zu2/6Ij+QwZj7ebNSvyUOBm7Wa838MFiAcznXtMUHPfxwNYNG7Fl/XrEhscjTZeO8WN+R/9fe6t9/KLLj1i61BE//TAIY34fgfl2M7BmzUr8NmwIOnTujDFjxyH4wgU4bdoEl13OqlduzeplGPzzT2j9/idYtGgNhgz5lcpqi+9/HYDTAedxYO8BtG/fHgPp+PmdPK2+FLGUZmVzz6PWWycCJwi3Jre0wL3wwgsy4vQfwNUE7s/JU7DI3h4T//hDLc+bOxfTZkzFuEnj4LJ/Dxy3OWDc2DHw9/XDsiVL4e9/Aj17foep06dj0bLlCA4Ow+oVq7Bu7VL81LcHPI+4w2m7C7x8vLHZaR01zjPR/asfcOL4WThs2YItjpuQdpMCFx4eBju72Thy5DBycrKQl5eDBJKYiZNmkUS44MKFQMyc/gdWrd6J0WPmkDycJ/mciEMHd8Jl3yGq0zyKO4pVy+di8vi5cN3rhVOnTmLAoP5wP3xEqRvpEDWafI9PmQ6UCqn7Y2UepERPNa78hv4xCJwuLhorNu7AZk8/xJDArdt7FEs278aCpasw7o8pmLt0LeZvdMZW530kPkOxbP1m2K/eiKDIZIz+cx4mzVmKA94nsHqrC7btP4KAkDgMHDUZPmcuYd7yjfD0OYP5i9fCYed+nLschd1UZ112juonVFU1uBoLJsflUUShlWf/+LZdLveq5eehgI5hXloq1pF4zV2yGBOmTceIMeOxzWkX+v7YD5GRURg7bjycd++G73FfeLnSeV67AfbzFiIkIgbDx47HshUrSa5GIjDgFOJjo+G8fTumT/kTffv0w5FDR2FHsjZ79jT6AjAO+/Z4Ys9ud/wxYTLGkCQdO+6ByZOmY+umfdjrcgRjRv2BJSsXo8f3PbBthxOO0rleaDcH27Y4UBmz4X/6JH4eOADLVq9GAfcMc49gAd/2VKfo+kKJUfwKkJEeB6et6xAcFIQVS+2pvj7ITs8hwdqJ8+f9MGeuPTZsdsbhw6fxc58hSIqPo+tnCZYTP/X7mc7HYkz+cwqc6AvKpjUr4EivGXRt7t65CzsdtmHZgkUIJEEbNmI45iyYh6979cTyVSvUl6Lly1Zi0ZLlOHrcH1l5ecjMzddus/I5EoEThFuWW1rgpPftn0FFApeemobxY8dh+rRpWLF8OS4GXcCWzZuxdv0a2NnPxXbn7Thxyp8amKVYtNAehz0OI/mKDstJ2AYM/A3denwDP7/TJHbLsGSJHcX1RkRkGDKzcxGTSA3c+hWYOHk8unbpDXdXb6xZtYoEbvNNC1xCQpzqgfP09EBWVoYSuJi4OEyfsxxuHv5I0UVj86o5WLHhAP6ctwXhkZHYtGIaDjivxgGf01i6bj3CQ32xYdVsTJlgh/NnQxAVFYG58+1wzJd74MwFjuvBfVmWAlfETqSqxa0t5c/PQHJMOG3bEVs9fRGfX4BFW/ZgpdM+zJhnj9/HjIMdiZzLsVMIJPldsXY9Bo+eiJ+HjiVBC8eQsTPx2+gZOOB1Eht2uGGX23GcuBCDkRPn4nx4DMneTrh6nMDKtU7wpDLi9BnY5LwHSemZKFANvaGC0HrdSAVI4Aqp9ob+QuND+lzdEu32r3pAvrAIWcl6LLebR/I2DfNJzo+dOIUDbocwY9oskuZwTJ85A0e8vBASHIwD23fBadU6bNu6TT3jt2TtOqyna2f+gvmIJXmLi47EhtVrMGn8H+jWuRvc9hzEMvtlWL9+JWbPmodT/hdw1MsX48bRF4c/p+JC8AksmL8ERzxOwo2ulTGjJmDpyiX4ZfAv8PL2xPkzZ7BqyRJs2bAR6+n8xSUlYrqdHbaQJOaRJLOIlV5U1xlK+JmzApLbglz6YuKBX/p9j5EkWF99+QUG9BuCsJAoHHLfiwsXT8J+8QpsdXKDj89FjBg6Aek6HV3Py7F6zUr0/bUffVlxwpatm7Ga6rxyyTxs374FV1KvkLw5U50dsGjBXASd8UW/AUMwhY7vbLtp8PByh5fXEXzz9Xf4se+v2LVnH/R0HrPpmuFn4OQWqiDc2tyyAnf33Xf/nZUTbEhFApeakor5c+chVZ+CbErPSEtXArduwzrYLbSDy34XxCfEYts2J3zdrTsuh4bhTOBZ2C9aAm+f45hvvxiOjjuxeIE91qxejO/7dIWvnzd27NpHjfkmjBw7DI47ttK6feC27wg2rFuHTQ4bb/oWam5uNuztF2DxYntERoYjJCQYLnv2YOS4mXDafRhxly9gyYxxWLHxAKbaO+FyRDQ2LiWB274Ku474wZ5kI+KyPzaumIPxo6bA3e0oLgVfQv+BA3HwsKfWs6Y0ztCjo+qlDVngFH6r5I1juKeE684PvfPD8IXpuBJ3GcvWbYaThw8Sc3MxdMo8uPnRcVu2EstIfoMuR2LbIR/sPegBZxcXnDh7ETPmr4SbVxBJ3nosWOaIeUu3YPXm/dh76Djl1+HHARNwOigC85c4wNP7HBYtXo8dzq64HJOAbfsPQJeRpToBtdaeJU17So//Y4FjtFvCZQLHbqr2QQ0+KEZOaibWkVxGJeugo3qnkIj7kcRNmjgF0dExGD9hPB1nF5w+4Y9j+93gtHItlixcggS6foaNn4CNDg5YaL8Q8fFxCLl4AZPGjYPPkaP4oecPcHNxw3ISuI3rV2GunT0CT13CMW9fdTv+zynTceGSHxbZL4f3kQAcdPPG77+PxaIVizBw+EB4H/NC0NmzWL10KRw2b4HdXDsEh4Wi74D+WMo9cHmFKCJKR6pcb+DrjtbJycmg/XKkbQ6Go4Mj1tH10ad3P6qLL/bv341LIYFYsnwNHLcfIIELwsjhfyCT/nivXLYEK1atwI8//4R5ixZh5qzpdI2vIFGdjeXLFyAyLgIOJPKOm7fRcZqHsAunsGj1RkTFJ2DZykVw3u8MRydHeHocxeQ/Z2DO/IWIprRMEuJCNViDEYEThFuVv9GRbkzgeN43Gbjwz6AigSugb/qhl0KQl8OjNekbP72PiY5GdGw0LoYFIyo2CrFxMdi92xmzZsxUkqfWCb0MDxIdN4/DSElNJxkKR1JiBK4kR8Db2xMBZy4gPSsDQZcCcdjrIPx9TyMuOkGVHRsfi1w1Qs/EjUzrZQhXE7iiogJkZ2ciMPA03N3dVE9cbm4OkvXJJJB+8HQ/jMuXwhEZRftx6RKysnMQERaJhNgEJOqicDkqCOmZOsRS+gl/XyxcOBd/Tp6OUaMn4lRggNYDV9poaqNQi4t49GQeNai56nZkPokQD5TIJtQQhxIWOR6kkI3crBScCwmBq48/3I/6IDJJp55Ry8zKxoULwTjk7YeYNBLmzGwEXwyG1zE/HPU9hSskUGFRcYjXpSM8NhGXwqPh7X8aifp0hEXHw9vvNOKv6Eiq9SQZTti8xRmHSYK4ByyHB0Ko27glaoSoNtqV+93oWJXkg5W5QI1cZVnj0bLa6GLjSM4C9WB+PqLCopBRUIAcw+3V1NQ0XAi6QGUX0vlNwnE/Hxw96omCzAwS5XBs3bQZs+YvQP/hI0iqwhBCYpXBD+vT+Qk+fx6+3j447XcK8XT+o0hc42IiEEZfBNJSspB8JYX2/xJdT/Q+PQbhtH5yUjqS4lNw8QLFR4TgzMUz0KckIzM9DTEREYgKj4CTkxNmzJ5NAjcA+w4eVIMYSnik7A0KHI9eLSzMJSHSIyoyQg2E4fPMgzZSU9Jpv88hLjaW6ncWQcEX6RwFIPhSFM6fDVYDNSLDQxEVFYmAs+dw+Kg3zpwLRG5OGnRJUfA5dhSHPI8gMTEGSVEROEHH4eLFMLo+D5G474fXydNII+lOTrwC90PuOHLMR8kb974x+SzVfDpF4AThluWWFbgaNWqIwP1DqEjguNeLhaywoFCbUkGNIixQo+Myc7OQlpWOYz7eah45hy1btTQeLcijAKlxz+H3+YVKAAsLM0gCUokcZOcVq2lI8gozqaws5OcWaSMZ1dQP3CNUdrdLNUum9TKEqwkcT0PBU21wTxzfPuXpN3hkKstVATXIhXmkWLn8IHgGcvO1KSryc0hgqA75hWlUp1SKIxnLK4Lj1g0YPXoYxpC8bdu2F0m6ZPCtR03geHtcW+O0EvkoKMoleSvkGGRQMpNVwjmocS3hKTZ4RGkBMkkEUmm7WflFSvIyyZny8kto20UkSEVIIXnIZWmidB75mkMSkk77lEX7kUWCmsmvJFoZeSRntO2sonxkc3xBPhKTU+HqdpTEIRRpubQd2o8sNQUKyqY1K+b+wxI1gCGb9ieDR2wWadNwlPCUHUV8zuncl2gCx6NcC3n0JB27LErLLeFzWKyuDyX4xTyqOJ/qnIOcvCzkZabD/+hRTJ44EcNGjcH8pcuRnZuLHILPSRHVs5DqzqM5uczifB4swCNoecAAHcc8kic+H3n8O598TaVr8bk8CpXjecRrDnKJgkIerUn5qOzT/icx9c+pGDlqFOwW8vN3EWoQA9QtVD5p2vVzPaGwgKej4WsoS4kRXxOFVBf2cO6RzMvLVp+N3LwUEuRsOkd8rrQ6F3Fafo4abcqfg0zeDx4pS9dHUT7f1qf8arQw1T07C4VZtB/0WcmltGw6tym5eUqaeWQ3jybOos8VTy3Do1BzC3m6FXkGThBudW5Zgatdu7YI3D+EigSOUfNq8UPgPO8UNRaF1OhkkxjlF3ODkof0jFQkxMcjLTVN5ePnjdToOGpQeEqJfG4E87gxyqB4nrKDGvF8nhKBG7Z0koYcEjhtygglDJUgcAwLG4sbD2LgZZ4brbiE54DLpQa4UJt/i9K5Hvw8UV5moXreiaUgJz/TIBiF0F2JQ1RUKKKj4qBPyaTGkxpcpXBcHa6QNo2Iek6MRSg7G34BZ7Df8yh2HfbFzsPHscvTFy5HfLGblvcf9oGrpw+c6XWXx3G4uB3DXop38fDFPvdjcDMsbz/sR++94ep6hF59aL3jcHbnvFTOIVr/0DH1fo8HLVP6Pip/ryev64Pdbl5w3HUI2/YewY6DPthBcTvcebu+OEjbdKf13SnuANVhH9XF5fBRqo+XJgZkefy8W4n6wXTeV5I8JXF8OxFKsvJKtDnbWCB4XreC7BwlcHl8bgtJRIrpuJLgZ6am0LHjHs1oxCZd0eZ7I8EopOPO55qFS31JyOM52ri3i89briZtfLc5X7t9W8jSw9cJ5SOHNUwvwlO10DZ5W0VaD2ghlZeRmq62GUEk6nRIJpnhLxXFPIiBRe4GBI6dnK+dPL7e81i+WOJ4yhLefrFhgAxtvyCNjlGeEnQ1V5ua0oTkjafZ4efVivi64qlkaD8pvqSQyivMUlPxqDnj+JjT9VZCxy6Hjjv3bOaX8JcZ/sF6/kwV0peeAjX6lD00n88DSxtE4AThVuaWFjgrhQhVkIoEjuVNCZxB3lSvTRHfuuGJZvNUb1khN8Tcw0UNTX6eNlcXtyU8WS43OAXcMFOjkp+XhuLiDCVROdQQ53BvCk9qW8QNGrdEtMlinlCXn8e6OYHTJrbl24GFqhdOTXxbwmXnqx63Qm5EuceomOfU4l5GnnTW8MC6oe5qgmJ+SJwlLz9bNdj51DDn0f5qgxiMAqdtUzWitBQdn4RefX/DM698gCavtUODl9viiZfp9ZX2ePLlz9DklbZo/FIb1H+xLR5/+XM81eITNHixDZ56tT2atvwYzV5ujYaUt/4rnfB0y0/QvMUH6rVRS17vCzRu2ZGWO+Kplzppry93Qv1n2tC2vqRyOlCejmjw3Kdo3OIzPEnr1G/ZGo+/0oa23wZNqT5NW7bBM7S9pi1om1SPhq+0xhMvvYenX38PmTxvGx1UHq1ZROeyQM3HR/LB55lvpSqx026rFnAvHR8nypufrfVs5pNo5bHYF7Og5al50nJJqvh2HwsIy5gqQ0kQT6vCkmicqFh7XrCAe0pZ5PN5rjfuBeM50zLUOVTSRhdHHsdzbyVLHUs5Cxz3jPFcdwU8wXEOsmmZRZPngsvjiZKz89VzcEbRuZ7APXD8SwcsbSxGfE1xrxjfYeZrhq8JFrjC4kzaTi5yi3mKD94f3laWoQeOJxUuoi8LPJkyLWfzvHK0DgufymcY6UrXJApSkEPby87jHs0cqn+u+oyxMBYU8f4aBI4uOeMvTYjACcKtiwicYHOuJnB8iyw/VxM0Y29ccQk36vnaHGGMmpSVG3+tweMHrLnRVg1OIU+Yy419tuqBK6bGnW8z5VELnUsNM99C5caYb0vxA/T89JtxWtxSZzOtlyFcTeDU7VKqFwscoy1rv8TAIplL28wh4eB6cb3z86nRp4Y5K48FheuijfDT9ov3W2uU8/n2K/dGqa3wYAVDjw43oLRIxSFRl4avvx+MJ5q/h1rNWuPhZm1RvWkbVH+6LR5q+hlqP9MONZu2xQO0/FDzDqj99Ed4uOmnqPN8Bzzy9Ieo0/QjPPj0p6jWvCPqPNMKdZv8F7We+oDKaouazTqiesNPUfPpz1G7eSc81KQdHnyqHao3aotHnu2slms83R4PN6G8tM2az36GB5q3RvUX2uJBen3o6Va0PdpWkzZ4ROWhOj3TGrWe/S9qN3sZadn8aw1QkqZ64Uh6WSC4p4ifceNrQR0zJbiGPCR6JXyMinkC2jxk0zHOIrFiUVciU8wT1paoW+l8DWll8G1TOpb5LMf52gTEJWpICLhfjXv+1PNn3AunJihOUV8OCgq4Fw0qnm+x5hZkaj3BLEo8KTBLXCELF0/kW6R6xLhHiwcxFOZwr+uN9cBxjx9PKMy3ytWIY3BPtDYxcD7f4qU0vr1bUJRJ28km+TI8ApDLEx/zZMU8UbEmcCywSlQLeToT7pEm2WXxZKlVx0SbKDiPv8DwbXYUqJ5F/mUKlur8Ip6TTxO4AoPAqV++EIEThFsWETjB5iiBu57fQjUE1XiD20KT1tDYBWV8C02nStPUCE1laYY0o4IVK/kxmhpLkZmr/aWgNbpa41tamxKeq43HW2q/klBieFifR/PxrzBwHNSEu9pzX6X1B/c8cr9gocqrBaMwqmSVP4uyxCenk8ANwRPN/ov6zd5HrUbvoM7THxAfESRoT7+PR+n9I/SeqdeE3jf5EI+QpD3a5D0F56319Me0/D4eI+rx+k20MuqS4D3KZdE6dZrQMlFXvec8HPehSud4Xn6E8tekNH6t0/RjtU5dw3pqfapT/affwFPPvoocfhaNb8/xryAYelK1I8eywP+anBXuMlMHiV81lTaePe610/ooy45gaeBzop4X5GVDVDkM/xpOG/fylZTwE4SGvIaMqkeYb2aXcH+ooaIVlGmeduOBVzR2E/O2yrbH4sppfD1rR8h4XRvm1TOsbXKJa8fMUAT3ZqudLS2We3gNXxI4ukgrg1cxrFYa1ATRBplWX5xYVun65c9yamqqIAj/Y0TgBJvTu3dvbNiwAY6OjjbEwYB5/N+JVgcHWmaM8ebvrXP1+m9x3Imlqx2wyWk//pi+CMPGzMToiQuI+Rg2djaGjmFmYejYWYblOcRcDBs9F0NLsaM4hpbHzFPLw9R7Oy1dxVvBuL55PDHESpwpw2mbo8fNxKCBw7F5syM2bdoKJ8ftcHTYjq1bnNRrORy3Wey7bbn6cf/fU9l1u/HyHBwcsHXrVsUWngxbEIRbAv61KvP21kaIwN2ujBo1CufOnUNYWJjwl7iMkMtROB8ShdDIRASHx+FCWBzOXIikuBhFUEhs6fJ5tRyH85cSEGSAl43vjcumceb5zNOtrXut91pcPELCYhAaGoGIiChcvhyByIhohIdHUlw47Zs1zPdf+F9w+fJlOk/h6pUxTQsNDRUE4X+M9MAJNmfSpEmIjY216P4Vrh9dSpqaJT85NR3JaUwGUjKyoEvLVMu6VO01OZXhfAylG+Bl43vjsnmctbQbiTd/r+J4vjVdGjKzcpCenoE0qmMa1TGV9qNiLPdf+N9h/tyNIAi3BiJwgs1hgYuPj1cPPwt/kYw0pGakICUtBRnZJEGZJDoZqYqU9BSkUjy/pqTrVR6NVEWq4fVqy9beXyveHGtl8yvD8sZylpmZjQwWT10KWObSSUotsbL/wt+OaUNhHm8ueYIg/P2IwAk2hwUuLi7O4tuDcP2ks6SlJiMzQ480emXS03Qa6Wav1uA0a+nW4qylV5TPWK61dENcGsmksfFPSeH9KBMC8/0Ubh2MjYTxvbngCYLwv0UETrA5xh448wZCuH7S+TWVRIga1PS0VGRwHC8rON4KLE63AFzvNK5zBve4aX94zPdPuPUxbTjM0wRB+PsRgRNsjvTA3TzpqdRwppIApWZawRhvms7LtwLS2AuCINgCETjB5ojA3TyalGUhPSVbe61o2TTuliCT6s8Sx71w14vl/guCIAjlEYETbI4IXGXAozczS1FidBVYntJSszVSDK9myyx7pfEmaekGzONL1zNNs5JPrV+6TpZWdwtJuxrm+y4IgiCYIwIn2BwRuJsnlUeYZuiuEz1S0tOIdCKDyDS8GjHGmy9XBK9fUT7zeMuy1T6k66+PNMZy/wVBEITyiMAJNkcE7uZJJbnRZySTnCWXvhqXzeP1LHE8nUh6qkGi0qFP53nkNKnTXk2XtTymacb85dcpv65pueb5TJd5AENaus5S1ozCZpomPXCCIAjXhQicYHNE4CoDbY43FrmKKEtPMcDiVzmwtJnHXS3eFGP9lcgpjMsVvZrvuyAIgmCOCJxgc0TgBEEQBKFyEYETbI4InCAIgiBULiJwgs0RgRMEQRCEykUETrA5InCCIAiCULmIwAk2RwROEARBECoXETjB5ojACYIgCELlIgIn2BwROEEQBEGoXETgBJsjAicIgiAIlYsInGBzROAEQRAEoXIRgRNsjgicIAiCIFQuInCCzRGBEwRBEITKRQROsDkicIIgCIJQuYjACTZHBE4QBEEQKhcROMHmiMAJgiAIQuUiAifYHBE4QRAEQahcROAEmyMCJwiCIAiViwicYHNE4ARBEAShchGBE2yOCJwgCIIgVC4icILNEYETBEEQhMpFBE6wOSJwgiAIglC5iMAJNkcEThAEQRAqFxE4weaIwAmCIAhC5SICJ9gcEThBEARBqFxE4ASbIwInCIIgCJWLCJxgc0TgBEEQBKFyEYETbI4InCAIgiBULiJwgs0RgRMEQRCEykUETrA5InCCIAiCULmIwAk2RwROEARBECoXETjB5ojACYIgCELlIgIn2BwROEEQBEGoXETgBJsjAicIgiAIlYsInGBzROAEQRAEoXIRgRNsjgicIAiCIFQuInCCzRGBEwRBEITKRQROsDkicIIgCIJQuYjACTZHBE4QBEEQKhcROMHmiMAJgiAIQuUiAifYHBE4QRAEQahcROAEmyMCJwiCIAiViwicYHNE4ARBEAShchGBE2yOCJwgCIIgVC4icILNEYETBEEQhMpFBE6wOSJwgiAIglC5iMAJNkcEThAEQRAqFxE4weZoAhdruOjSiQwT+D3HpxB6QmeA35vD6aav5lQUb552PfnM81QUb05F6Vfb/rXKvpH0a+Uxp6J48/SK8l3vNivKc7W0q237esq+nrpVlOdq275Wui3LNi3XWrpp3NXSraVdK/1aZRvjr5Z2rTym+cypKN407WbLrijdmHa1dPOyzN+bx19vunk+a1SUdqNlm+czf28t7VrHpaK0irZpnqeidGo7UvK013RuMyhfehLSMmJoOZnScgzp3L6kQmtvLCWoKiMCJ9icSZMmmggcf4gykZaaZSDTEJ+ifQiNqPfGD6/hA6zem7yWpllLN/vgm8bxsnkeq+teK91YB5O6WOQzLFuts5WyTdcrl34dZVdUd4uyzdav6H2FZZvtr0XZJts0z2exLfOyzdaxSDds27xs0zqZ7q9F2abrmx8XYxkm27Sog+k6V6vbXynbEGct3nT/jHks8lVUlnn6NcquKJ/Fssl6pvtbrmyTfKZlWuSrqA5m65Tbpsl787Kt1c08n+n2rMVbK8Min5V1rL63Em+6/YryWSxbqZP5OqZcreyr1cGYZrFNk/em61jkM9mWxbatrG9etmkZFvmMy+lITSmAaj9I3NIpLT09EekZkbSsQ7q+gCgCy1uqKpfbGmOHwT8DETjB5lgInBK3bBP4g8Vix9+SjH88eNkaXMa10k1fzZevxl8p+3reXyv+WmnXk+9qdb/eY1FR2tXKNs9nHnctrqdsTr9W2RWlX63sitYxp6J8V6v7rXDMK1r/WmUby7xW2RWlX0/ZV+NqZVcUb55WUb5rlV1R3a+n7KulXa1s0/UqWp+pqO62LPta613PcblW2RXV/VplU5uRkg/tS38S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>

[image4]: <data:image/png;base64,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>

[image5]: <data:image/png;base64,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>

[image6]: <data:image/png;base64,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>

[image7]: <data:image/png;base64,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>

[image8]: <data:image/png;base64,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>

[image9]: <data:image/png;base64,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EEIIITKbyCCEEEIIITKbyCCEEEIIITKbyCCEEEIIITKbyCCEEEIIITKbyCCEEEIIITKbyHBK+Bcq/B88IYQQQghx/jkjASeEEEIIIS4okUEIIYQQQmQ2kUEIIYQQQmQ2kUEIIYQQQmQ2kUEIIYQQQmQ2kUEIIYQQQmQ2kUEIIYQQQmQ2kUEIIYQQQmQ2kUEIIYQQQmQ2kUEIIYQQQmQ2keEP07hxY/fJJ5+4O++8002ePNnNnj3bFStWLEr3v8Tq1avdkCFDIvu54rXXXnMVKlSI7OeaN99807366quR/Xzz6KOPuk2bNrkmTZpEx84GtO2iRYvce++956pUqRIdF0JcWPBDZcqUieznEnzChfC7mcb777/vatasGdmXLFniNUHSLs6YyHBaDB482P30009u3rx5KVurVq3cnj173D333OPeeecd99FHH7krrrgiOvevzJVXXukmTpxo/6/snAu4gQMHur1796a+L1u2zFWqVClKd65BuFN20h5Cm9A2V199dXQMOnXq5L7//nt37bXXpmx169b11/fjjz+6fPnypewjR450+/btc3Xq1MmSR7oCbsyYMT7vpD03rrrqKv+8h+19rrn33nvdtm3bIrsQuVG0aFHXpk0b3xfwyQcPHvR/k+nON19//bUbNWpUZD+b4IfKly8f2XOCQEOpUqUie27gd0Pfs3HjxgvidzMNfFV2flUC7qwTGU4LBuzNmze77du3p2wScH9zJUuWzCLgzjUmZOz7n1nALVy40IujBg0apGwm4BB24cwuJwGXLq+//nq2jiY3GBS4Rq41eexc0adPH7d79+7ILkRuzJw5061bt8517tzZfycixbOUTHe+OXz48F9CwOF/JOBichJw4qwTGdKG2d2KFStc6dKl3Zo1a1Lh6pwE3PDhw91XX33lHnroIdejRw8/Cxs6dKibMmWK27BhgytRooS766673LFjx/w55Pevf/3L5z1//nw/YDJ4v/HGG6569epZ6oIg+PLLL72jYlb04IMPevuhQ4d8NKZcuXLuyJEj/jP2HTt2uG+//dZVrlzZDRs2zB04cMBdfPHFXlQgFJ566il/7JVXXnEtWrTw59SrV89Nnz7dXXfdde7555933bp183bqybUw0yXK1qFDB1ejRg03a9YsnwfROAZfc5zMQiifOi1YsMC3CZGixx57zJ04ccJt2bLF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>

[image10]: <data:image/png;base64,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>

[image11]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnAAAAE1CAYAAABnbt3hAACAAElEQVR4Xuy9v2ocyff/PTew0QYbbDDoBoQv4CNwInDwzVY4MOIJVjgwgxPhYFdiwQgHizYwgwMxKyyYfTCMAsM4EB4HYhwIWmAxChQ0KGiEggYFfQ31q1N/T52qHo2kkTSyT/BCM9XV9b9OvftUtabRaDQEwzAMwzAM86CIAhiGYRiGYZjZJgpgGIZhGIZhZpsogGEYhmEYhpltooCp8Msvv4hff/2VuSLQbj/99FPUngzDMAzDMIgo4Mb8/PPPkTBhrgZtU4ZhGIZhGEQUcCPY8zYdoB1p206XptjYL0XvBQ3X5BeVKA/aUXhIWxSfWvrzs66KvxDFuQdkWaD8d1mWqspEOxHOMAzDMLdEFBDR3c9FWVVqkaLXKFSIMJrPZ9B+34KwCtr0aDuKa6FtOxEv+qKQ6Ubhl/GqWyvm6kEC7lZpxWPvz4EMK6OwuylPDAs4hmEY5o6JAkKkIFBC45oC7kzeF4T98TkI82mfJeOdDdZImtv+nkD8rInq7LNYC+Jel23xjZb7hkD9Pv8Rhq0NzlQ9aFwLbduJuK6Ae5eJ/swKOBBIYZ1anwr1UEHDBn/G994FLOAYhmGYOyYKSCMX+KkIuPfftFgjQo4CHisQb1jYbR/FXizP7Ao4KPd2IlwB7RCJVA1t24kIBFxL9ItKNH/bEP3jQomgzd+aLi4IHhAdmRPRkqIvWibMijO4v3eo768uSrEyZ/PDAs5/hvy9MNeoOHMrorOfq+/5fgel0xDDE5t+EdbHXr+oVLnU96c9kcu4G18r0bZpPO6KkQxrmrJA+VW4GreFWNnKRFHq9OdRuouvezrfshDDt0s6/JEvJzDcWgnKAu1RXuhrxUlPhWEB13wpH3qKYXAPwzAMw0yZKCDNNQVcJISsgFN/60XSmfFYYZGX2oYErCcLs42ua+Gn78XhIPh0mj5dHxch49l8sBfNlUWKsG/vfTmop22cULXCMw6fnoDLylKM9rqiuydFyflArJq4VsCtb3VE50susl3595+WOjuGBRykUZW56Mh4vYMCnY1LC7hNSM8AZ9Gq075O5xTas1Dhaks+1+Kn8UyKqCKT4V3RP0wLuE0p1npP9eeFnZFKpynH5PCNifNmqNreloUKOEi/J/PNZF1G/y6oa015D5SjK8OHJ6XITfkzEHpVqeuwoz3QTVMOEGfQvtmnrrqWnWqhZgVc83cpJOX97SdxHRiGYRhmikQBaa4p4EAgwV8lbmDLUwk3K8LMdmjkOVtz26Nw3za6ZkUSCKYwrwk8cFY8mu9YQIZesrQHbpyAw3nDvdirlhKdGFwODG3biUgIOOe5auityNGW9sJZAaeukS1ULOAoIIj057SAsyzKNEc7i+b7uqiOu/7FgrmO8pjB54V/R/Le1SifgMddUX3dUJ/BG6c/LzmPoRKZhRaKsYDDW63+ntW9Ugm1ZpTPZhgGbfpRe+EgreHf3otpUQLuyYYUulKIIi8nwzAMw9wSUUCaawo4EEZrShB9k5xpAZbwOCnPV1K0bacP+pstWC+o6gScFmPYo2av1Qurqws4LNiUVw/VsT4fTZ2HDrfr0tOlJP/3PyIWEgIOX4drVmhNKuCUF+2iFNleT3mlJhFwvRy8dni8tEV51HeeOYu9vvAS0tWeL1xeDOQLZVRiyWydggdttLOghZX1xkUCLvTqhefV5kV2IoXcRS76L5uq/SC9MO+2qIzXsapGooO2fn2auRh+LUT+oRWKP4ZhGIa5HaKANDcRcOD5koJGfa4RcEqoGQHmtzUt4danBdLynri0gANx5PIj27b1wupmAk4JRiQ66/Ox1+O8ANq2EzF1AdeU4kaKFrQleLmAa6o4ShC5vDdCD1wCOFs2LNC5NgKUPf8QpqO8cYdSYF0MxSY6mze5gNOMIB3w4NV44PIP+nxcKBRpmosCBGi2Zc7SMQzDMMztEQWkoQLOvp16GP6vMCpC9JanET6w1WjEDYRj0QPizoox+kaqFUTgxdu24cYDhwUbpE23Vm1+7jMSS+OEFZSHnmXzQs169VICzgtRe1+dh01z+2fg8PVaAQf9eToU/b1u9BIDtFkB3rOdgRiVsO04XsDBGbJ+wtOGz5b19jKRn+vxBOXo78h4u5kopJBaROXFwEsLUBYsNGH7FcJCr9lkAq59WInyZOjO5JVf1qNy6jNw3isI28IQdwjnBXdle5AzcI25ljrrl72DrWP9uf04rgvDMAzD3JAo4EZQEfJDMOZN0vHX15S3cTsK19C2ZRiGYRiGMUQBN4KKkB+CWoHmSXkH7QsZNK6Fti3DMAzDMIwhCrgR8EPsVIh890wg4LS3LdwaTr6cYeAftGcYhmEYZgxRwI3hH7O/ObRNGYZhGIZhEFEAwzAMwzAMM9tEAQzDMAzDMMxsEwUwDMMwDMMws00UwDAMwzAMw8w2UQDDMAzDMAwz20QBDMMwDMMwzGwTBTAMwzAMwzCzTRQwFX755Zfof5s9dKBOtJ4Mc998j3NtmvC8ZRjmOyUKuBE/wi8x0DozzH1BxyZTD/+6CcMw3xlRQEDzt3VRlJX6zc7yNBPNRBwMNZoPg7Xwd0rffxv7M1e0zldlczcTeVGqNlXtur8ZxXkotD4Vrh6Yto0ztyBaW4Pg2gqEv+iLAoVNMrZuzLtM9F8kwu+Kx21R5T3RouE3gI5NZjy0/RiGYR4wUQCiLTK7wJ5rwZG9W0zE81CDOVVAWFX1P/5+PeA3SiuxjcK2j3Sd47gaWuerMP+qZwTLSHS3emJwkInyoB3Fuy5LbwdSHA6j8Nti4eWm6Gx1FFWVi4H5vGyuDwvdltnBQPT3M5Ed5lrAGAGn7+2J4qISxafW7Yq46wi4V13Ru+o9dwgdm8x4aPsxDMM8YKIAxKJYfIK+ywWwqjLvXUlADeZUuaaAWxucic9/xOHAmUwv/UP0azKvb4nwmywCLVGVWSJ8emiP2O3mUUc4NhZE+7AS/ZfNKJ7CCLjw/koM3yTiTovrCLjr3HOH0DEbPoxsizXzGR5KbDiN861C3//47OJXZ/ozUFVnJK8YSBfPmW/ofps2nWsQf9t8hjzd9URcjy4zzF3rOYc5DuMHp4XTttD2YxiGecBEAfV8hwIuZeQtsEDQMIDWeVKafw/FaKfOg9kS/aISi6/7YnQOnk4dvvjaeuwy0Xvt7116o8OVd2trRXuupCiyYYCN29nPlYeruijEyhwqz+8dUZrwfHc1UaaG6B2aLdKLMrg3RTA2nvVELu9rJuIpagRc9jaOW1fOjV0Yj6YNdjfEIr5vbslt/VdFrsOwGHvSlmI6Fz0jMFNtZL3POo1+tPUJAhXCfVhbeRH150V09GAo2k8hTAr4Q+tt1XHnn4PnUsdbfeTTbv624dp+8M+S6ByibWlEMDbr5ocKxwJs2x0RoKLLggUczJ/giEENkPfYeAlRFs4/X65UXIeqzzcl4mx8Vd6jby7/bxUIunhu0/ZjGIZ5wEQBNTSVga71qBgiY/urfnq3AgobZTC6Nhw+Y+OPF4Mza9TRAgXiKnjal9+tt4EKr1oBJ9NLhl9yH63zpMCCv54I12gB13vmwzIQFEcd/X1OX18y1wY7Ky4eCCUbj3rg4DvuM2g/8HKtfIR4hQuffzSPyuLL5EXboow/Ep0xIg4LOF2OURTHQQRcWwqo8utGJPjqygnp4+18exYPPm98he3+Ms7TCLj+KYwdn2ZdG+F7orQa4wUciL+mDZ+bF/Oq3UIBB2Xw+UL7GqHZWAiuNV/qtrpUwIHoSYgoLHQsdk7WiS4r4FL31qHnZEJAWhKizIss7T108y0R16K8b3ANCVMt4LZlGXR6UCdsdyy0/RiGYR4wUUDEINeGefh3nffIQ40toDwMZDtFb3mET/7WmMM1+EvTsQKOCjS13YkXmff+SRyoE2J4WylJzSIS1JkcxsdEHpuDaowA0gKticJoeoAVE/PP1tV5ssKcTbRCIhRw/gxjAIgIKQh7x6XyOLX+Vy/K17f66oWLUnmTiloxo8vrBRwVXhHBGbhOfRmS5dT1CuPq9oMXJCDd0c5CnJYUY8VpGY3j2jYy99TVeZyAW/x7qNIpT4Zi3l2PPXA4PYivPsu2oeWHvC4VcGjc2nrA99QxAbhWJ3IAew405cW6DCvkIuGXmE82/cgTmIjr7pG2BG8Nw2d1v8zPbqXqtOO60fZjGIZ5wEQBIbDVBMa4mOxcFTW2gDWqADa8sYDTBrdWWBkBZw20Z9uFW+5MwM0tiP97uiSWEjRJ2yx9yKV4qBEqRoDgMBBAw3+1wHFC5zFc097Q0UEmBrsdkcGLAmMEHL5f8deyud4Ug2OIXyZfTgHPD2ydZns985LC5AKu8UYLGBrHkdhCrYeWcwIBt5VoZynGRl+l6P26GWy3jm2jawo4QL1tfC7j5H3RSnjgxgo4Uv4rCTiF9mjB+E150a7kgaNn2SYCzpCSeZqYT04gGu/huLia7SDczm0r4HA6LOAYhvnOiQIccGYLjHAXv8jgaCUX/tjghjijGp3XQV404kFzoHvgLzbkVAxi6gRcbT6X3Be3xeRAufFZJ08s4PDWaMDzfrD4lxAvEHDW89UUm1/T297NR/NOYOp77PadZUVtNTov4ty6SrdOzAD0fOTC20yWayg2f4vzn1TA1ZVzdS8ce/qa3jbtHoOIT3j/jBhrH2ivpU23ro3sPalzecD6F7xV21Tfbb/Moz4eQf983RATC7jGqhTOI9Ex827+9VD18dUE3K/aE+e8UuEZODt3lEBLzB16Bi4tpsYTecoToizw8OHribiA9bj5sDUnNGn81HYybT+GYZgHTBTgqPsfX/qA/eQCzm2pUIP+qxZiiuQWq77mDHYg+rSHwXsW9BN/dM8lZRi3RRQtQAbaTlcFvEnqUL4pjz6YHwu4RmNerGxpEV2VUhwcem9PdqpFSHkyUPd5T9Ci2Nz358EAOAxv8xv+t6q8Twtv4N+N6DRGe5vpFxTmVvR957k6SH9VAQeow/gHue8bWQ91jm9CATeunJt7I5du/x/zIgfKV7/4INvtZKjDsTdtDsavbPuPWkSl2kin1dThx113/hADL53APcVBR5bNi7KOfflD0n1l58ikAk6/vGL7uPN7c2IPnN/6rBJet3R4MHfMPMQCDgCBRMUQJci7SsydhCij88/dh7aBbblgTqfSVUKtSgs4GqbOP97ym+AMwzB3RBRwI6hxnXVSRl5zG/9GhGGuQ1N0jiYTcMx4aPsxDMM8YKKAG/HwfkqLvP0GRNu7IbTODHOb4DdsKXRsMvXwT2kxDPOdEQXcmJ9//jkynrPNWiDg7L8kiOP9qupG68sw06Y41i+odHb0Fm150o3iAHc71/Q/0A22Ng1pL/bswPOWYZjvkCiAYRiGYRiGmW2iAIZhGIZhGGa2iQIYhmEYhmGY2SYKYBiGYRiGYWabKIBhGIZhGIaZbaIAhmEYhmEYZraJAhiGYRiGYZjZJgqYCr/88kv0v5hmDf7Hnt83D2EMTpMfYTzfdZ9CfrQMDMMwM0IUcCMe2i8x/AiL3o/GQxuD04a2x/fAffcp2wmGYWaQKADRFCv/9N2PfLsfBR8DNXz3Af4Rbv1TWWdRHAytw9VYEN3jSmTvmolrk5GVlWglwqdN8IPo77LgP+lP0reXAenDD9rTcE0b/ZD77UL790eDtsd0uLv+S0HreB/QMk0NNReLOPyegDmc+t1dhmFmjigA0RL9ohLleSnKUi/0/Rc0Tgg1er/+8Xn8z+yo3x39JrZp+ATAT15F98n0gvwg/4r81imB1uFKPOuJXBrf6qgjFui1GSMl4DpbHTE8zJVIz94tRvdcBRZwswFtj+lwN/239HaQFA+0jvcBLVNdWSchL4ZkLj5sARfUh2GYuyIKqGX9S3mpEadG71IBdwOogFO/YSrFII0H3NaP0w/OK1F8aolMpp/vLkfXZ4mUgMPXqyqP7rkKsyzgoK7f3m8nvLNmXKgHiboxsqbuW4vCQ2D82QcF+M3Qy+Lbhwv7vT5/D5QXxvi43x+l7TEd7qb/Wp+KpBCgdQSg7b69j8PhN1tdP5MHuqo6M32k49g+8n2nf+811Xe0THVlnYRAJH0HAu469zAMc2OigFpggQaxQsMx1OjdpYADg16XF42LoXW4CiB6es8aYvOrXFjPB8G14Umht58vvHHe2PVbl+2nOgy8nP6+plh601PXy5OB2PytgxbOtmr/+ecddb047onVR2F+Km2UH+ZyAZe+r7Ofi8J4YIvjfnCtd2jyPM9FJxBwvh5Aqh4rW3rh0l7dpnyK99u5nd/NlvTcispfh8v6mnwXX5u0y0IM3y4FZaL9C4u4XpCpgIvHSNJTK+9PCwUEEWOT3KMeOFB5QJylhAPGju+rCDjoh+y0dO3VdNfGjadx/ReihcyiGyP5fkeszPnrkH76GAYZB/9/3+UH4DxoHVVbVGkBtzY4E9vou3uok32E40Me6vuEfYfLU6ByunaZW3JtAO2c7W5EbZW81wg4aAd1v5y/i8E94dyg6VlwH7s58cjPn7LIxXBrJbgH5q/vm54Kw2JMlbXwebr5XvoyRvVJlI1hmFshCiC03OQsDjqJ6yHU6CnjeHbmFir/BGyJvRvak4aMq1uo9NMxjreN0znajvN3bNdep3WYmMcd73Wb2xRDaQib5trKR7kgvaT3tNVWq/0+bxY5LOAyMKanViQ11eKIhY9a6F5qcQNn76zXLJ1fSJ2AW/j/1kXvqBT5h7QHceOJ/dwUG/ulyWdBpWfLAuRqnGgBF9ZDlm83D+txMRSbaJGHRaBp83zSEaMLXTYIdw8Nj+bFvPzbPoB8Rq5M84/C84e0f4MxcA0BFyzuNSjPGEobxhod1xQ3xuG7HOef34cCYxxw76QCbrCzgtq2i8Zg/Xga338haoyica089WZs0XQaT2SeeU8s2/zJOKjzatE6AkkBF4gxbS+0zdDeVuxxswIa950KM31H86NlomWtqhJd13N3+Hf6bGzsgatEy7YD9JFsoyX4/KIfzY3qaywMYU50XDvaObEQ9G9Diuz2YakeOOH7UIrFtpvbHls2OJvrr+v53kG2QD28modQ9sAxzL0QBdQyOK2Q8U1DjR71wCljGQiptIDbTlyn9wbxJvD01Z21w+XX24Ax2bu4rr28CtvizVCMdhb05zkjfOXTdOt/3ogXF+BZG4ruX14sYQEHwqT7GOeDt660x8Jdw140k1/2qR3kh0kJODgD13m7LpaRJ4/S+rsnBgeZOgvp2sIsLDR9K+CuVA8VP25zKGvrw0iU8nNx2EeLmBTL4JE4z5Plpv3rSS/MACzykCcNn2RcAVYEWAEAYXXjzQL5gQA5sw81E+Zl762LS9tj/tm66HwaigLOsoKgKqygqh9P4/svBISKFw86LhwpSKej+zp7m8jfpJUSArSOFNceTsBtO3FHBRz0EYTrB8VvQd/59OKjGLRMYVnbovyyTuK0QvGKiAVc6P2219P2KHFMQc4JdQ3PCTlHnT1yyH480P3oH4JCoCyFtPU99HBm5zsti+0/FnAMcy9EAfW8hC0O/9SVgho9uihRT8VVBJxaZG9ZwM0/WRJLT2MWE0IBhAU1aCBw7fWFlx0xOIYtB/Rk/mhZ5Oc6rn3ipgKOLoa1wodsg0J+uhzYE+BJCTgaJwI8JmCoTzLRlWKvvZdPLOAmrgfEL0daTCKsOG7+r6WFr1x4/NbSvMhOpKC8yAMvIED711Mn4NZUHVPjJxyL9dhxjccnHdcUyPPb4LP3+pEtvnHUlRfAbaE9JZXa8hrsQrt2JxZw9f0XEouuuxdw9mygFXDYU48F3GcksKkHjvYdzYOW6c4EXDQ3aD6aZfmgFcyJawu4XAy/FiL/gPrGzHc6Rzdf6vRZwDHMvRAFeF53Rf9v7ykKPXDg8SmjNxep0aPCKt72mFzABeLPGOpUvCB/x/Z0t1DnNgOxZgFRB3+bj+ZdGBh6LXp9WGPOb4VgAadEoduOmldblrXCBy246fxCriPgwq2ZRfMvU+CzfkPZb6lYQasFnHpaR9tqY+vR0It6M5G/3Wa2aeYflsQ8qmsHFuGL8FwQ7d9gDCQWZsibhgHaQ3MWhQNqaw6PY/oSROIcFVzH45M+zMRn4LZryzaxgHveD9q6+edgIgE3vv9CYLyV+35bD2/FjiCdMVuodBxAWv3ncR60jhT8cEdFt/OmkT5RAhq+T9B3AC0TLWtyC/VN2huutjbtvWMEXPPvYe3cwKTnxPgtVOgbt22LsHn3c/xm+rLaccDzPbwn3W8Mw9wqUYDn2abo20OrsHjud9H1CQWc8W5YcLh+akYkDXAozOCAMsSF6/Sw8t29xLCgjCT1LADLu+ChaoqFNwNXr9HeprnecgeGy1O/DRK+xLDoXnTQh8HHeK7wOTabX1mg/EKuI+CgPOD9grjZf6tiXt6Ht5PtwWk4XB2+herrAdvIY+sBkAPgdqwN3Isgpdg0Lza0/jWHvU2ZwgPfqTGohVAAjDXzEBCEI0EVn9f0RALO3aPTSY1DCI8eMGQZ7D3b9FpCwEX1INcB2oe2j/RLMa2JBNz4/gtRnqhHq648cFC+ia4vvuq6a6ENSYwDma+Ni8NpHWlb0Gt2S5wKcC3K0/fY8FTfAbTetqzlFyNe51bcuIT53f8nfGEAs7mv7aq6d4yA0+mGc2M1IaJgTtjyB3PiyaroHui8YI52X2F73QxefMj3rWfO5w3n4LAw9S9Klap+TROO69M+0F5AWkaGYaZOFHAjqNG7S+yZFhoOpAy2hdZhpgBPndnyYCaD9u+PBm2P26Zu23Oa0DreB7RMDMMw90wUcCPu+rcKI2A7hLwkAZ6+bRrPMNO/dTjXEn04TGy2PJjJuPcxeM/Q9rht7kLA3XefzrSdYBjmRyUKuBH3/ZuFwBkWcGqbLH2OCZi13zjsnRRidDBQB4Rzsn3BTMYsjMH7hLbHbXMXAu6++3TW7ATDMEwjETAV7vuJeRLYKH/fPIQxOE1+hPF8133KnjeGYWaYKIBhGIZhGIaZbaIAhmEYhmEYZraJAhiGYRiGYZjZJgpgGIZhGIZhZpsogGEYhmEYhpltogCGYRiGYRhmtokCGIZhGIZhmNkmCrgxP//8c/T/lJgYaCfadgzDMAzDMBMQBdyIu/5Hmw+d+/5HofRHtG+H1I+W/8DMbYgq78XhNfSP9Q+O3/TXDuBXPbK3C1H4nfKsK8qDtlig4bcAjO3+C/jcVD+u3lOfmY19/rF55jtH2pn8oroTO3PPRAG1FHIRyd7F4RgqUB4Ga+Lbexo2PS5Lm7bhRLzL5AKV1/5O6qQLPgu4e+Bx+woCbln1UbbbERvRtasxEwLuRe8eBNwCCzhE++DuBRysHWwDZhdYLzCtRJwHhbQzLOAQC29BMNxEwG2TH5k3wI/PV9/ENg2vZU1UZ58T4ddjbXAm86//rdRJCSaALN8auvb5rBLbiXsstA0nQgq48hwM8TC+9mogiqK8NwEX/zYmC7hxVFVW31dvhpfOOSaNF3DTAfqJhj0MWqI6bCfC7w4q4B5uW84qLdEvqkT4JNz/+JgG057vD4QoIGZuQwzLSuTFLQi4KzNdAXcmDcvZYC0KvypUtAX88Xls3WkbToQUcNneQJQVnbRNsfm1EoOj+/PAsYC7GmMFHPTzJXOOSTNtg/5wRcf9L9As4G4bFnDTnu8PhCggAkRCKTsYBshliwkVJ55YwGnvV+yxAr4hj5YNo25eYNvds+bCsCADgQZbmPramfj8B8pHCqu0eNt2+V+2/WlJ1QEzTijSNpwIs7AvyL/Dv5sufHUPzkuNRPsQCTi13VqJ7lZH5CXUy4s29/nJRrCt0j/V8TryHuh/t+X3rCeqIpPhXdE/TIi/xy3ROyzFQN4H9+pwKeCOMrUNCGFQlkUTfxE8ifJ7T4ZnBeRZxmlKchMH8q0OjLGZa6kyjj51RXdvpNJZNvll8nNx1DXxNkV13HXu9IWdkc/HpAHlgjT81qYsc577NAi4DYcXlRjt2K3JDfUdPsN8qcpcpd07KNTWoY5jDKZsq03VHrlur7+WST7LovMlF/kX35aZ6r9Sfe/s9FVbNk18lZ8s88ZvfjzQMlsDB3lmsp9gTHR2BkG7t2V4mQ9Ve/f2czHahYW3qfLSfa/Dq9IvwpB2eTxQ6anxUvR1XJk2jDm/1Y/EvOz7kRxDOs2e6v/Rv36LV6ejx1pVlomHFYPqQ9nfh/1gXIb19SJZjTlZP5vn8I1pL1IeSFOVB/WTaveon3wZVHvKMgzf6nDor3y/p+7T49v2l15ws1L3ZXdPtuf5QKya9NS4lmXRY16XxeYFD0jFUV/lNVLjwcxbWQaYt9AOcA3aYeHlpr4/H6h81p/p+62AsvNvaOZmIcdu/6UdP3reFhd6fsAYro7MnDZ2AMqXtAMEJ+AmaMvmSzl2TJ4wxm2/ufZV4xXbMD+WtX1L25DGk7ZKNwN78QnqBbbSjmHykKlsprWNbdWPto3wnKPHivDDqx1n1ra5cRagbRUOC8ftSPRlmv0dY/sqbzsxaiyfV66PIQzbinDsUdrqGlAWuRhurSTiaNScNDYtP+6prVY8hnS71o8hlY8dQ2AHT+Sc2+uqa5CGHf+4zdW4Q2WH/KAMqj92h7IMy2JdpV3qNeYf6MewXVsfczVeoR2t7Wo/MXmZeY/nGrZDM04U4DGNaDtj2gJOoz1qgfh5/22McEp74GAb1n4GYbhtPoNwcvHVdq0XhDhemNbkwg3fY6HXgO0juObLiKFtOBHIMwMDd/DKftbn4gIBFxAObDAW3SMwZNgIrweCpzEnFwpzz8K/I2noVhPpelIeOD9ptYDyBkqW/c9x99p4lZgnYYNzcsZBllMbYV3HJroGxiHf1YsFiEH9eT1Kw9bTlhmnUZc3tBVsZcMZNbU4pra1IZ5r4/CJd2IP3GOZz9fNsEwv+qL4qA2uEnBSOEVpGMKFQX5+6a+B6NTptpLn89a/lNF5SzzGsMBo/Ek8w7Jfqq8b5jsRcFt4UVty5W+SBxM8Bim0ry0pAReIdxfPtD8pTy8P27PWazQXjzeF6a8gzPWXFnD4rJFaOEz++DMAZbFxYVH3aTZF50hfgzJE+SnC8YYFHOQTtLMKk+32HD7Hc8COYWsH6JysY1IPHPR7MJZqoDbMj2X9ANVM3APjJwyHh5LLBRzcV35Z99ekwLRzsk7AjR1nAZcJuNA+Np72anYziAfuEltRi3kIoHMdgLqlwuvGkP4cjqGlDzm61grt1ZuhG/Pj2tw9sBBwu9F2pfeA7XJ9f8m8n3GiAIf2wvhBeGcCDrYcqzoRlRJwa2HaSAAGni8i4EBUbUfpG9GH4l0JVfb4TB+Ixbqzdrj9sBDE0HbGC3t2YQ33qposICxCAddUT+LZcSFKiBsMbBBvpZyAiyh9/0QWlcF4GrJPbdH6X+qJMiXCYuPoJ2OcT8oN3oM3MdXTs1+I1IJFUQtVbBS1d0oLE1gAO491uVJpJMtMAEHTnoPP68r7VhpDqya/XSwfwZNhX+RFKcrA83lNAScNsPf0WdrOI6nqiIQyJSVo7DUvJtqh4TTAeFonYdDPeqHHBruhF4qg/duovqGAo31tjSqk3X2Mr8V9agnzwmnF9dXihfa5iUfKExh5kwbNQxHV14fX91e85YVFTrgYxWKZAtfg/jg/YJyAG5F21ulnyoMYzwE3P4wdgDlZZwcwkwo4XTYsUD3OhsHZX9Te4ViOhbEl1UeTCDi4j7a3jVsn4MaOs6AM8bgOx620VcrO+Pjp7U4ynsaOPXovQT6A5R+WovCUDQDqxpD+nGpXey0cl2oeoXal7efmxvkgyMvnOUbAkXt0/xibdcm8n3GiAAdMFIxqSNjKOK9xUTemJOAQsJUZbj1OIOAQ4wRcnQfOs63i12191pG65zY9cLCdobYYc7uFGBr8wHgSTwYMYmts/NP0RuiBS9D8TT7pSoOhRUzI1QQcecK8BMhXGew57TVKlzE2ivBEquotjZP1Vtqn9bo06OIVsqGEDtR1SX7f+FopgeiNGfzrCml8rZu+odtaf76mgKt5qrbGVgm4pHG3+cSCxl7zi176X5zUeeDsm7HTFnArH4twXNj+Q3EtMPZpmE4rrq/2ANTYr0sMea1Rf6rnXxRe44HT/XUTAZcWOFAG7+nEjBNwKe9JLnpP4XM8B/zi66mzA5hJBZzunzgPvLgDoQ2bTMDFfbSAyhGKG7zAw32phxpA1ct5tZqun8aOs4DYVoXjloi+GnEVjadLbMU4mn8PE+JP2zg9LkLqxpD+HNv+SQTcuDan3jQfPkbApTxwdqfkknk/40QBtQQeuBf6/A1dMKg48Uwu4EBYueuJ7VQswiwg1FIicJyAqzsDh8MgfpC/8Q7GIlIDZU+mictBoO08EXhhB14NpLj2W3fY4IOxs+cW4IwUNmR+4V1U9WqacHx+oreXifzce0bUeYxdfdYhdR4DtkHKI30eSYfFk9iW3YpHleZOXwyP8VaupzrVZ68gXxCXKt8n4Cks3RkjKKeuc2wUVbmkYQJPWBBu0lBpw7kOU8+ozAnUOLDtZwRGuEjBOby+OrMzKvE2NRVwlWqv4ceE+CL9HJ+BCz3kdD5iUoIG32sXveAc1cGYM3CneHtxugJOL66VO6tWHmaJBdgQjIOeGJgxlK5vU485Uw9ow/xjujzUkEN51Pm2VD8F46g35gyc7a/rCzh8RrGzOxDZiUnziT7yYvOz7aD7TpZtZyj6b0MBlzoD584GJeaAXXydHTD3aDug/10Ljm+JBVx9W9ozTnq+D3S9H3eC86ShDZtMwDXfDN3ZKRi/5QVsc4b9q89t9sXo2G/1wZk85Wn7pM9q9fdHLn31L1kqe764lPcV0Tizts2NM0LroxmPkK8aI6GAK07t2Up9PquZSMOKx9HHjupjCIvPwNUIyrdD15djzxASGzDuDFztGJpQwIVt3g3aHLcr5GfDldfuVNZlD9adcA3A91jb1bIPHZfM+xknCqglEHDQ+LKjs3d46y0l4LQXC6OFzJr69xrBNSTwfHi87ai3I/X1bRfuX2IArJgbK+BUPvF2p/aWaYKXHtw9FRFwuI5pL1v0AgWCtvNEUAHXWHZnvABs8BdfW8NQidVH9MnEL7z9vFJGptnQnq4eHOiuzMHW//S5t4U3cIBYplUWYrSXOm8DaDEI6O/xJPZlnxcrW0OTZqmEQ5xeQ21D2nxX0NM+lNFuC0M59UKSFnDqZYaE98LWE7D1jMqcQAljd1ZiSXlAsSHowIsLULbzXAz+WUJtHRquzX3Tzl8S3hPaz09WRdcc6gW6r/z8m5aAazxaEYUy5LJMUjj3/tRP4yv/SCFa0w/TF3DyiR8eEqAcF5BXTZ8a3Di4kGPoRD/I1Nd3Xr1Rb8fc5u/Ge3CJIR/bT6YMKk1Zhrb1Vsr+suMTyuX76/oCrjG35PoH+iHf9y/awLzF+dnwIRyHkeUavA4FHLD4Sh+OB3BaqTkAceCvswMSbwcmF3Dj27IpslM/zuyugrVhxWGX2LDJBBxg04Vx3fkdn4GT4+3TSIkPGG/6LJ4f0/PPzQF8c2/Tpjm3ouY5hPdfL5Ldh5pxFrHo8s22VlS+wbh9tOryHveCQeMJ2LdK9bH+7m1FOPYIr7QwtPE6z+fjOAaw1dYWZx/W3e6FG0MX4XiMxtCEAg5wbS7HbdDmql39+LBlaH0Y6bF/HAs4GFN1tuuyeT/jRAE34qH9EoMVazS8HhCKsegbx7j/A3ffv8TAMA8B8J56w88w02HWF2r6oMUwhCjgRvz000+RSJlttCewzjtG415N7GlSXkQLtBdtQ4ZhQvQLVWnvDsNcFxZwzAMnCpgKD80Td9ew541hxrEgCvvi1EUpun8u1Zz9YZjrwwKOeeBEAQzDMAzDMMxsEwUwDMMwDMMws00UwDAMwzAMw8w2UQDDMAzDMAwz20QBDMMwDMMwzGwTBTAMwzAMwzCzTRTAMAzDMAzDzDZRAMMwDMMwDDPbRAEMwzAMwzDMbBMFMAzDMAzDMLNNFPB98i4T/ReJcIZhGIZhmIdHFPB9wgKOYRiGYZjvhyjg5kixlOeFGP23or/PtUT/tBKjT13R3RuJsqrEsom7KONWhRRXOx3RPyxEVZaiOmzr+170RfbOp9v6VLgfH4b7IJ3eVkd0tnoyvDTxmupzB8J3h0a0LYvOl1xkuxC3IxZkvOaboSiPB+re4Ym9l2EYhmEY5kEQBdwcKa5GW033fXBeieq466/PdUTxqaU+V1KEBffKa5MIOBBpgz/Da231eVWKQB0ngHjgVvdKkW0txfEYhmEYhmFmnyjg5oBYeum/Z1KkgVALMCKtqkbk/vaEAi5O0wq04qIS5clQdP9aDsuEt1CfbKp7hv+ti+VHOH+GYRiGYZiZJwq4OUQsDS+IBw7htz4Nj7uBgCs+mm1YSfsQhFraAxczL1b+GzlPHy2TZf55V4xk+VrR/QzDMAzDMDNLFHBzqFh60hZZWYl8v6fOoPX2MrPd2RAbX0tR5kN1lm2Yl6I6GnkB11hQXrKuOc82OvYeOO2Nq9TZOUhzKK/pe9omn64YHIPIM1u5UgxWp0OVFog1EIOQpz2T15RhcE4vuf3KMAzDMAwzW0QBN4cKOEnztw1RgidOiqWyyMWiu7YoilKHFwcdsTKHtlAlnQMt1KrzUbCFqjxsW0O3fVoc9k14y+dzisVY04Uvye+tfzN9b1mI7L9VFYcFHMMwDMMwD4Qo4J4JBRzDMAzDMAwTEQXcMyzgGIZhGIZhLiEKuGdYwDEMwzAMw1xCFMAwDMMwDMPMNlEAwzAMwzAMM9tEAQzDMAzDMMxsEwUwDMMwDMMws00UwDAMwzAMw8w2UQDDMAzDMAwz20QBU+GXX34Rv/7663cF1InWk2EYhmEoP/30U7SGUGBNgXj0XoaZkCjgRkwyaB86tM4MwzAMY6FrxmWwiGOuSRQQ8s78Zqjlkn+ySwfmw2BNfHuPvr//Jqqj7UQ8Da3zRLzRv9sahD3tidz8NqsLe94XBY2HeSHvuajEAg2/a3A51Bgp4jg3pi2KTy39WeZXHrTvv94PmO7eyP/u8GFPbD6bj+IwV+Hyfzre2s1F9nYhCmdmD/id7XYi/DrQNWMSaBqNxrKyq9luR2xE134spjmPppnWDBAFhHz3Am5NfD6rxDYK2z7SdY3jamidJ2KuLTKZZguFLeyMVD7dx3FYdH+SJdH+kifCb4fRaS56L+LwOxFwU2FV5LvTTO/uWHo7uNHisvi3foAoTzLR/aQ/V1Upmom4Pxp5Mbxm214u4EKmN19r5yJzba4j4OrGDl0zJoGmoR7mp2r/flygn2jYd0IUEND6VFzJSNFBOQusDc7E5z/icOBMLmRng7UoHIRdVX1LhCcm2oSAOBvteOU/vJAL6tehKL+sB2FV3ovuTdMS/WJSsXdzQKT1U4vGgxFw007v7oB5mFooJqGXyzF1MYrCG3MbojofiFUa/oNxnYVbc1UBN735WjsXmWtznXFQdw9dMyaBpgF2NXsXp81cHegnGvadEAUErH8pr7To0UE5C4wTcCDSthPhAIg7GgbQOk/M015g8MELMnyzJKqi78JK2N5S7d0U2WmpPSVlgTwl2pNn78dAWGc/d9tkqYW5fVgF+YWiRn+ef95xaa4+8nm6vNT9vhxjBdyjFVUmuK847ouNJ4k4inn5lOTrO3y75MoTl1MytyIKELsXhcj3Oy4cFsjmbxuif1yotDZ/a6pwVW9Xh7rFLyyDDV9603P3wtajq4Op98qW8VLLssy7tOra0vBkQ5RQfhme7W6IRVSGlS3rIatUO8CWuiu7GT8bu5nr5/ZTWo8QGFPl3moUDoAXbvAnfG6ptKHtIM3ydOjaTjG35PKrilz0XulwNd5MP6zMxelboE62bXXfQjga4xelalt3j2zb/gtoC922o91V17Yw7qBt7b3FcfjAs/ha91d5mone60V0jfTvC31cgbZt3djC5S1PBrJ9OpcLOFUP/dnlI0ktzLZekLe9R7ebvqfzu+4POhfBq+/mYiJfJf6f6H6F8qqHcrmgbXzS3v7Qviy6foYxQMsIwHxI2ybMZePJtLG85tr4zTB4wFV983Uj+B7n0wjK4sKR3SnleB1urQT39A4LN/+sncRiTOVtvTay7SC+zUPN1bqxY6BrxiSE9Wr7tFG9bZ0AXCewe1CG0Xl6bAV2xdlXCA/nILbP2k4u6n4y/QdjRn0/Rw+Exg668aTGjblPfu+jOQhthsuHH0zVZ2lnkuMSjWcA2z9ri/C4zGTbqHtT/UTmRv1cCOff6qtLjjfdD1FAACx85XnpF5t32CDG0EEJ+PNl2yIUTPp7HA+EVeW+n7nzaNvimwxfg89/fA4EFsS3njQXx1Ar4N5/S4dfch+t81XwQkcauOOuOtMFC6wOW5CTaKjPO7zo+oH0pCuqo475joQTfaInLncvJjyXCTg1aV9aQ7sov/stn1D4TCbg2h8Hzihs7MPkSseD/mtG4WkBpyedT2dxaySFsP4M7eHHaFOla69FIhCx/EEbxia9Jg1AiYxz86WexCqeOV7QssIF+invmTON49oS+tkbQF0ffQ3SS5Ux9MC10XiQ/TxGOOk0R6JTE2fk8pPjUYo523bw4AZl0fGgHcvoXiiTr599IInzgLaFPJokHNrRC1fdttXXTf0d2va079oWymk901rA+P7vHksjbkRsBnbqyAiCOT0/oD9q+7cRLtzjxhak7fpatsnKbh4t3BHBwjPeA6fqdYFEEyw+qN1GUDcjaOhDyGUCLt9ddtd0HX3bN/8cuHQhHZtfYy59RnKwYxZHwNgmGmf8eMJ2ELdx09u/hnxgyKHPbLyF5M5E+6BCY9uOxQXdPmjutQ9L0XvWUF7noVz424kHSTsOsuC6nqsd9x3mAraJk3rgwrUP1hYah6YReuAWlO3G883VqWEEHCoXJWlXjLjBc1CLZj0HlaCRaxR8tmPGtkvzbylsPhgRaOygTUfFLb3HC67ZuJcJOLC1qXGJx/PGVz+uMHhcwtlyPC4DD1wk4NJzwdp+ew3aG4/hGSEKqEdWiBoOCh2UFGgALcz02TN6HYDBvZ0Ih/jBywVSgFmRV1VoQkhxh8VgnRCDs27biXxwOqntVdomgcJH4PNuFtgiBdEG26m2HWFiKqNFnkA7n4YiO8y1eDZP2mMFnDQuIAbVRHuZPqR5mYCjk5wa3asKuMbcgmj93RMj+5SXnADtYBsZh6fKFnggLGYhpQsk9E0qDQqkmSoDtNc6CVPC5XkjWW9v0OO8XN3VPIrrUN8OVMA13NNt9y+/MNehF7M4XKVTWeOqPSbumhnX9jMel5Zx/eDB4zUEtm+jMNue5Ilbe1C1EbaeKncfWuii8lTam1XXv/oevwiPqxMI4fDeCbZQryjgcL1Cr7FFtwG1w1Ebk0UKC3jrdfDxW86++LOSw+QDIDD/bF3ZpsI+2Af2BKVZN57Uw026je0DBdjHdSlaQJyrF5ekbUyuO0829f3nuVi2Hu7keJV5HljvI+1HDbRpcSofBpBIqp+r9p7JBFzdWle7rgBYwAXtZ9F1gs9KwCWFtI6XGvtqfJE5iB9ggjEW5Y/GPrWD5sHDfldzysS9TMCFbanHpc3DliVuBw0el6qf0LgcL+DScyGy/VEbzARRwBiMVyE1kQx0UALgEcODX4sr7U2jcYE6YUXT8WnFAg4Lr1sVcFKg/N/TJbGUoJlon82vUlzNacNkBR4YK9jGgsFkPQmtj7ly544OMtHZ6k4o4OQTxP9aorOn3cH4ycpy1wIOnmYhjWy/L9p72gtC46TyjcNDAVce9WW7dDxGyND2uIqAS12LJnFjOgKu2EdlN6TuwXkGxu3RstjcJR7AGiAO9sCE12yfjllwYUHcQouaAdqM1sH2g+euBVwhhv+GZWo9TtwT5BkKuLqxFS/8ty/g+rR9t/RCTO1w1MZkkcJjZ9yiBd9hXOXnsr3zlDDTXm2wTYNdKI+2TXG8MeMJBEVNG6vzmnlP1R2+L33Ipb3UZabz0LIsHxCzE7loXxgP1LUFXC6GXwv5QIPGSe1ctfdMJuDq1rradQW4qoCrHYtpu/J9CbhwXGbQHlMQcIETJmqDmSAKQGyI7iezpSFRjSIn17L6HrrILXRQYi8ZgEVXrYAi91j026HpFwuwgKMevDoBV5fPZffF7XQFHndFcTxC26aAbMuTXLl9bRgeKMqtO0bArdh08JbHy753cSP0VobfDgvPOMYTPRRwcvK9tdcmE3B4+w5Ea1rApbfo6gQciOC6/OgCSQWcNXgU2i6OV4NLtlCvIeDg3wOkXiow7UDnFOBEo/qO+nmuE5wTSrHwNlPjbQOdQYKzSYMcb8mMW3Bh+zdub+gHvKWTpqnaNlUnKBPdQi0TWybApAKObp1Yavu3YRYq07bjxha0Bz6rqI4E1C6ahoSAc/OVQOsF21TwvZmIG87FhhhIwbVuhfzcuvp+HQE3j85pgjeM5kuPaVjbFMUbO55gnKfb2MbzW8ktKaCG6bI0oLx+LnSOzE7GuC3UJ12VVuqhx87dfo6PYei56rdQ6T14XnromlG71o1bV7CAk3WC+o3dQq0dizV2BWwbmYPQ9nYO3oaAU0chzLas/X5VAQfrSGR3yLhUO1GBgEPlm1DALfw7CuZf/fp1r0QBCL1IqzNw9sCgbbgXxrVMBg0dlPh/qoEgwgIOPFzV2WcX14speAPUiyd3Bs6ce8Pn2yxYwEEewXXIJ/V/3Wo8bBZwe6fyitvpKizpdgsGjTbIeIEBAzz61FVPe2WZ1wi4plrYRh/lU+HOUPVJZu4Bsd1NGR0zEeF/C6mn52M9SPX1caLDnI84HYr+HkzASQWcHD/5UObVE7k605KeAP1TuXgd9kVXlr1/kIuR+ncfaQHXeNJWnr18v6fq2tvzT8HjBRw8dBSi83EgutSLDOelTBmgXaAM+pp+suvv6CdvZRhOvVGh9Z5MwJknUdNX/X3ZB8bbAWWAeNAOUA7dDnKhlHmB12L4EeZb29V9cAwvIeg5qYxvUqA2xYr59zTFcSY6uwMz3nDZxy242pPq84RD0A3VDzBmbXh+nvZGQNuqvE3b2jop41lkqm17+7lqW7ewXlPAaYNs+mtHttexqSPqXzvG7P1qjNq2HTO22gelGss9GT7M5efDzLfZm6F5GYQQ1MPP1z4SX5aoXko42/nTUV4mW088F8EutD7qtoSyjeQcGB3n1xJw2UWp8lK2ISl4V9W4AdsE/1fQ2qY43uTjCbexFbn43kodFwjtpQXaE+ps52YTpQ/lt7YQ12UR5q0s9xBs4K7/9zxu7qrx6gWPFpSFaxc7V/U9aOygctE1w651dj2BtZDGoXULBVzDzTdVjh1Yf32daJtRsF3x9rXp5qDqB3hBAp07vQ0BB3PI2bddKcyP/dik47ROwIV2p6dtERmX6sWDQMDBbkFX99OEAk6vF3JOgrdYtndxOCJtMBNEATeCDsq7IthCvQJ3+W9EGIb5HtFHIuJw5keFrhmTQNNgZgyz+xKF3y9RwI24r5/Suq6Asy9TBFul4DWs6s8s0DozDPMDowx72kPE/JjQNeMy+Ke0Zh/l1S3RW+KzQRRwY37++edogN421xdwwFog4NRZu9SWqwTqRuvLMAzDMJarroH0fmYWaKuX72C7t6deDCzE8A19OebeiQIYhmEYhmGY2SYKYBiGYRiGYWabKIBhGIZhGIaZbaIAhmEYhmEYZraJAhiGYRiGYZjZJgpgGIZhGIZhZpsogGEYhmEYhpltogCGYRiGYRhmtokCGIZhGIZhmNkmCrgT1M9S5L0oXEF+yPoqxD+Ie3u4H8F93FZ10T+AyzAMwzAMc+tEAXfO0tuByAv0G2NXEHDd40Lkuy33/boCLsh/QpyAmwLtL7kovrajcIZhGIZhmARRwJ0DoisQQ1cQcFlVieLTzQXcdcTYde6po19UojpkAccwDMMwzEREATdi46sUItXIfQdBNXzjr8O17mMkWF70ZRjcY4AwJeDmxcpWpsJGnzbEYiKv9iG6rypcfu25JVFc6PBsa0U0TfylNz2RnZY6flnocJl/QfNP5NU7LERp0lw1YV7AtYL7VraGIof6gbg88Z49WrbhP0uqDFrA+jJk7+L8GYZhGIZhEFHAzZhrK6+Y/Z5LYVUVfX0+7HFX5B+WVDj2OKU8cNWpvGdOfx+BsKk5L5fywJVITJVw79cN9Xmw48Vc40lXVEcdF6/Wmza3IYZlJdpP4mtJAQeCUJbH59Nx+Y8rG3vgGIZhGIa5AlHAjVnYGZkt0AVRfllXAmy0s6C8c/ag/2UCrv/Sp6c9bWmBlRJwHSP8XD5SQMLn+WfrovNpKIrzUnvTTDhQl74um/coYlICLvQKWnQ8ur2Ly8YCjmEYhmGYKxAF3JynPe1pm2ur7dNersUJiBQb51IBh87AXVXApUVSU4upshCD3Y7obHVvTcD1tyB9zLpLK102FnAMwzAMw1yJKGAqgLgZfq3QOTMphC78ebBYwOkzbIorCrjqwAufWpH0XG9t2vDmnwMi4FD+mCdd5UG027mYlIBr/j0Mt1ARtWWzn099eRiGYRiGYcYQBUwF+2KA/r4uBuehhwkLuCaceZNxwSs2/Ni+koBT6Ujx1fk4UN/rRdKqijf61BXdvZEoy5wIOJQ/yWMRyifjD8Fztztw6acEXKOxqNIq86H2vsn49qWE+rLZOpaiszMU/bfy+0EpehO+icswDMMwzA9HFMAwDMMwDMPMNlEAwzAMwzAMM9tEAQzDMAzDMMxsEwUwDMMwDMMws00UwDAMwzAMw8w2UQDDMAzDMAwz20QBDMMwDMMwzGwTBTAMwzAMwzCzTRTAMAzDMAzDzDZRwFT45ZdfxK+//sp8J0B/0j5mGIZhGObeiAJuzM8//xwJAObhA/1K+5phGIZhmHshCrgR7Hn7vmFP3EOnLYpPrUT4LfGir34XOQqfcYZlJVqJ8PsD/97yPTO3MYPtM9usbOnf+y4+rkTX7oa2yG5pHsJvfNvfBd/YL0V1kUdxmFsjCoiYf94RwxPopEqUR12xlIhjoQs+Y1kTn8+qRPiM8cdncXb2OQ5H0D6flKU3PZGZcQTkH+7LmP3IsICbhGzmBMoMCbjH7Rlsn9mmlHOgu9UT/a37snl3I+DaByzg7pgoIKD5si87pxSj//TAm//fgmgm4lnoYg+sDc5kGmckfFt8q+5Y0Lz/poRDFH4HQP0//xGHTwOo09lgTX3WbV2JtUS8iZHtZNNLQft8Ip72RCkXoEUaDrzLRP9FInwCwHC0E+HfH9cUXlHbXjOd6zJOwEVlu0/uuF2uzAwJOOaKLImq6CfCb5eqKtD8uhsBNw0gvR/Dpk+FKMAjF91cdnp7LnGtBrrYAz+6gNs+qsR2Inw6rImzIym4TPueVd/Et6MbCjgJ9E11tB2FA7TPJ+LVQJRf1iPxD0bFeuTAyMFTffO3DdE71J664qAjVsz46xeVWsRG5zo+CAN3r1ncNnb1VgXQfpooR6MpstNSxykLkdU9Ec+tiKI0+Zz0XPjK1lDkUA4Z3vm96cK1kFx09+T7HZ/WoxXR2c91Wsd9sfEkXR8Ig3gu32Nt9NuHqJ7IKC++7qmw8jQTvdeLcR2k0fb3WY+JFiq2DerKk73zedi4YR5hOzZRvriNVl/VCbhU2bSX1oYVhz1XthSwK1BeyLgXpdsVwLsFxckQ9ZFewOC6LffqI31Pqn2hLWw+cF/YZn480EUxXDTD8ZjtbrgHGJumuzcQs34cladDM469gINwnGejsSqq3JfJAnVYfN1H/dlUfWPLg8dvY27Jl7XIRe+VDlfjUbVxgcZ0y7XPwr8jMfp3wafzuCOqr5t6PMz5cQ/32nlMgTbb+DTS+cj6bv7WVN9VWc5HQVxcHpxe8/eOGQuynLurJjxsRxWG5iKAxxe2O4N/lkRHjgssJGz/w3zzZVp07eb7yqPFTTi2bN9DPWyf1417K446B3qslzD2oF0PdLpBHzr0WHf5KvHox3+q7o0nvu4wn5MP2g1im6VdXEVlxOW18a2NArD90G0xr/tH9tnI9Flg0ys6zpkEUYCjuaUn0eobaQSMQd74LTVgPHSxPyMdAnx7D9eMgPvjswt390mhBd4q603S8S1rLn7oJdr2eVDhYYRblE8N1lsWllcD26DpdPQWaVwu3QY0j+vVMZX/mooDIlHlJT9Dmk7Aobpv4/xhqxS1Ca0PpFdJMYjDLLTPJ2NR5VEehQvN+lZHdL7kcnGTf/9piYWGERJlLjpb2tiUB3rhUuF57sbgprqeiwGk8deygAUKvMVwX2d3mPbuvOiLMh+KnoyTqTFdxnEay6KXw4LbUWkVF9YgQfrScB31RWdnoPLuPdP3VNVI9KXx6u/APV0VzxpBJRCkkYK0YCulOtXCjNZHpSPjZZ+6oruXq7ggbJb/gjSlAJaGvbO1KVqPpWGUCz5cv6werm1lPGhbJeCOMhem+v64W1seyAPaq7MFhrgUwzfmmmlHCIf8s7d2Eddt5O4p9aI3Wdn0vboNTVuV6Sd7qD+MkSHcL/vaCkB9jx47aqGXC4W+Ry9gBbSvvKcHC+CRzjfVvpGAM22m7pPfdXkvEXBzLRW3C+NRtV+lvNAuzRoBt/G1FKO9rqpDfp6bcC/ghrJewTGWN8NQRBmgDnk+cP1pxYQqjxm/Lu6ptgFwrS8X6OFbW365uKrxOFJtu6ziewHXmNt04wdY2BmJgRF/Ok007hMiE4A45fFA5a3iScFRFZkqYy4XeDvHaHkgPVWeZ9rRAHMByl4pe9H07SjHB7QjpIHnIswxOxcB2Ba21wr5UFCWXsCp+Ybshp0HkIe1Ob6vPAsvN3Xfn2dubKm+l/NsxTxAjBv3us+kaD2Asanna/dQlu1kIOsFc2AoNiJhvKzsKpTL2lU8/iEdNY5lv7kHCqi7mTdwrfy6QdLUKIFl0shAsLoyxgIO2yhrP2w6qh9lX3n7pccT2PSerJ+y6VvoIZipIwpw2AlffNFPjs3f9cJU7tknnBi62APjPHDb9jsICitWQHQgEQZ5gsDR6XhRAd/d/QgQH1bA2HtdulVCTBEgjssf3UPzw2WBz/hamF5CCF2jjmlP3rZpt23x+f1nVW97zzgRhssLQo4KRSvw6H0A7fOrAE9wUNfRzor32ozZStNjUC/CSmCQrYhwC3W1dsFPoxei6CzP444YVd5DY1n/UoruY/+9A+1rygPGafAniv+0l96SA+FhjFWqPjSu9YTRLT6aX+22Q9S2bSVc7HdYcOvaVy3GJI/0VknL3Qdx3IILvKzzwDWiskH7BvfKhQ0WXFovu6jR9KC8w7/DB0yI238On/UC1kTXlNh6ab+H7UsFHG6zpQ+5u69ewK2LwbkVPIY5v401TsDBfZ3oQRltoUrxnO/CA0uYJoWObXjIoONXXZdpOK8ZAsphharOq2PKjARcQ4tm+xmElP68rgSCu39OzymcvsXOB8WfgyA9uK8yYoKWB9KD8oAXENKYD9JdrWnHmryjNmiq9oGxp+dI+IBk7Q7kcbnN8fMDoONp3LjH9g+Asox2vFiHuZV/WErkSR4m6sY/XH/cVbsj+N7UnG3KMUrnF1An4MbZKLUGbNm0ltQDsx2rtbaMSREFOMBQQUOHRmD8okMXe2CcgAsEAxJwoUdKo7b1CFScWbbNPYGwuoKAi/PX5aX5q2u47AmSIuqqdawVVFbAac8h/A2EZo0HDr7j++LzefVb3Li/F58uiaUEoTGNUWLhwmxrkIU8N9ti2V5PdJXHAwkMcg4oOgP3aFk+Cev6tqInU2kcPuZqi2B0AE/EXfX0Fwk4Q2dPb+tYDyAY1b55MvRowxeVA4SSWXjU060sT7bfF2146q+QgMP1eaK3FYuTTHkjIG69gCvE8N+wLPB0T+tA25amEwlKVB4wpDQP8CLAAmPbcaA8aF1nE6CNgva8whk4uHedxPECLIyXskEQFwsUm0cG3iSzgOFrqk9q2pcKONpm9r44TbtoxvlZ4bNSkyZui83dTI/jvG/GMRJwKp9Sebq6xxAn7dnCdVD3lKNo/CqBKfvIL6YeKGPY9x3j6Q4F3PKu9USvKhGkw9uiBE81uZ/mocqFBEo8Xtqu3vXlgXhNMTgGWyHtxju/VQftqOxfrscLnoswx+zYT7UBFVFh3tqbpuJam+P6ihILONz348Z99NAUPNRpoZV8UGykBVx43Yx/aPN90q6JvoKydBL1qxdwsf2wbRaWzbe1TYMF3MREAR44t1QhF3bDCLgxh2npYg9MS8Cp7UO6PWqActnP2FM1PQE35i3SKQq42jrWCTgZHqVjtmdpGO4D1Y+GbZqmSTeZ368388BZVvdg68EYpmDxakrxNhKd4AzIFQScYl6s/DdKGjYwYv58R40HDjO3pNoIPm98rWKBYKAGCTwJ9slYe3r04mCPJcBnWh9ltE08G7dOYNCn21puIODgAS6Zh/H64Ha0C1TURtSjgpnQA7dB7oM8ruKB66lzSWMWMPV92gLucg+c3urT11TfB/0EzKsyWq8X7hvYRoWdEPB4pbZPgUjAEQ+c42nPPWxgII/AA+cIBRx4cFQZZV/b7dNGYyP0wI1hUgFXXx7PEMYw8RKDLbBjHM9F/d3k9bxPvFALShyDbdGOjNQRBQzuK3ptvIAbN+7vRMDBC2bEA5cC2mH4Jg6vF3D1NoraSxZw1yYKCNBvofrF3r1J+MKEkwWVLvb1YuDqAs6mkzqgD2XRn/X5sW0T7g/j28P+tBwxcH9d/lXNv9hQbWGE1/ZR6NFK5nmNOtJtV5XHGAH3+SwshxeSa6oeyTwM47Zf6RiZCBAKyvM1EP19EA3oSRnG0ulQ9Pe6SkwpQ2jOmeX5ZQIOztX1xfAjhLdFvg9nRbryaRyMR+xVgEUVztDA02BZ5uqwfSTgYBEx5zz02Q17kNqc41PnuzoiO4E62HIUojgNzzs1cRnNmbA8r/fAwVYQPmcDcb2xbqk8Oh8HovvCGkpzbmZH1v8YLYKkLtC2UC78EoO7PkbA2bM56jySvB/yyD/CvXp7yp2Nku3oFygop+0/2Y6Ho3oPXFS2xFkgdEYJl0vVX5YL4nY/ZfVn4Nz21pgFTH0P23dSAdf6qMsBfabPCaOFKXEGzqaj7qv0+SC4b3Tsz09lF+YcpzpLacdxKOD0w3U59jgLFXDtQ/MyivGGwPi117RnSucLnix1Bk55hEszpzqit2cfloiAa+jFGs6M4TCcJtybn6e3GicVcLQ8kJ7zkJ3qMar6XJ3Ja7t2BFtgBRiei/jsFYDHTinHTXZiRUU43mBc63mg+8raHN9XtI7jBdy4cX8TAafOqxm7etn4x2fboC6F8VhScBuNLjkDF9ioLW0/fN71Ag62arX3Fsq9oP4tSS96uGEMUUCEfasLFmC/NQbGKXRXA3Sxd4D4gTQq8hIDun6pgFP4A/6AFSH4cH+whWgEEYSnhWSML2MMzicUc36Lld6bPLt2jToCeItVhdUIONzGqXToCwzUgzj1t1DnluSEN28tgmF9Po+uN/UbZMf6fwzaN66q8/xSD9zmvh6b5RfwILT0ffA9eFPMA2+r2Tpv/lbjgXu8IQZ2zMuybqI3veCNM/+maVesGk+h8gQ+WnVpD9Hbre4NO2kg58cKpkVz8F4a1v9WVVxsrNXbqhcj0VUepXn/RmFZSqGUNriubSt78P0qAi58oxTysG1h2xEOU0M74gXKvSkIb7NFC/K4ssn8/oHD9aYNPm3WvrkI9c8L/xas9cwsvuq6twVx/1y2gAG4fScVcEGfyT6nC9MmHLY39en/g859wtuL5k1LuA8WLXtfx74NKOm+svaVCDjzoo33eMVQkRW8aWrax14L3y6UC7PxCEGYm1NFbryusYAD75h/0InThHuH/6XF5sQCrhGWB9KD8iy8GbixMNqzY6bl2hFsgW1HPBdhjsF1mzZ+4xre7gzPX8J40/nCfLPzAPKw5fF9RblMwNWP+5sIuNaHkbOrl41//PY22DwYqzQ9QP0vTze/2srDHIs2W15ko6CcyEbReRK2tX5Q1n3DAu4SooAbwb/EkAYGYyS07ov35P+80a1leh3Bv8SQJr2VyzC3hDneEoUz02FuM37bl2FmjyjgxvBvoaaAM3T0HOD9EbwsgbZT1XnFmm1i/i3UeljAMXfF4KP2fo626jw+zHUojjP9Us6OPh5UnngPJcPMKFHAVGBP3PcFe97GwwKOuStg22z0oRX92w/mZsARD789uy6WarfvGWZmiAIYhmEYhmGY2SYKYBiGYRiGYWabKIBhGIZhGIaZbaIAhmEYhmEYZraJAhiGYRiGYZjZJgpgGIZhGIZhZpsogGEu5Uf6NzH8L1QY5vb56aefork3S4AdgDLScjPMPRIFMMxYfsR/1Mz/xJhhbo+HZFNo2RnmHokCbhH6e373xLOuyC8q9/uJ14X+HuDtE/4u4H1BDdqPwn154qLfQ7wiG/ul+j1BGn6XwG+nZqdVzY/T3wXx73cydw/8HmfKhtG5Nsvclx24FvDbsqnfSp3bEFXei38H+pZJ/Q7stHD/TP2e6nZPRAEe80PXMfWLiV5saHx7z4wIuBc9FnA3gBq0hwz8dBj+flbzM2IW2hZ3wU0FXPvg/gXcsJQ2oMxF72MnunY3sICbBWZVwKXsgP15wRS0/DNLnYB73L4XkXMnAu6e6nZPRAH1QMPIDsjeLcTXEsDCE/680IwIuGvTDgbf3S8I34+Ag3H07X0cDqjfY63i3439fKYfBmj4dTmTaZ0N1sLw99/iMARti5uM6UmN2U0F3F1w2VyoqkL0X8Tht0nYvizgZoH7FnCpOZ8KAzswztbQ8t/EDtwqdQKOMPanAN9l15+75N5Jbd51GFuHazDrNtcQBdSSXVRi+HczCq+jTsA1f9twnrnO7yi9Jxuid6g9eNnuhlhMpAlAw3YOCvW7deVxT6w+aqjvKs1T3OhNkZ2WOrws0G8HttVAUp+Vl7EQK1vG23hRiPlEnu1D7E3UixEsCFCX/rHOu0R5q7o/gWuln9jyu/qtPVkWqJ+NC2nY3+ArDjpixf0GX1MsvenptE8GYvO3Tq2RgPLhJw5XP8nGbiYK8IDIsPZTH2fxtUlblrv32v4w9qKKb+uK41uoMbsOkPZVBdxUkQa6Lv9vUPej7SgcwO1Avc3ZO3Pt0Ypr77LIk79ZmRpPjca8yAszXouR6Js+wQKu+bKvfgtz84lJy44pyL9mzoQCUM9BP2aHclzpOWjjuf6Xc8GPxfDhBYBy+/t8fYL8YQFB1yANmDdQhtG5b7P55x0xPNHpFCfDwC5APhufRqKAesryqjEqv6s0z0dhfgbavlbA4fka2B5JZz9P1DsE4ti+LU56Jrwp7cewpuyZtgHy2uAcyjsI0qsq6xltyr636UId9XXbJ4EdQUDbunFn4lubC9vWdmzku6sujqoDhAf11O2z+Fr/kDtO05bP2iJlv7ZW3DVrP1W7RPbT22CwYTMn4MbYgV9/3Z7IDug28OPtKnZAs+jjqfGtw619Brx9NkJlbkn3oeyL4T9LKC2wIWYcHXbF6qs6AecFJ56fcd9op43FrjFuLKh8emLD2iOE6mtyrxVwdkwUx+GRCjdWgjUpBnSCHdurJswLuFhM43RduBKX827tH8k5osYusVk0rRkjCqgFd+AkJAXcSSayshSdrY7o7uWBQcvMNgtcU4391YscDBi94qDn4lVyoIJx6IBQkd83rFGSHVHmQ9GT8TI5qLO31nMYC7iqkKJwq6fijf6NPYzLf3Xk9YEoDyHfTdF6rAUc1GW011V1KWWa6yZvqHt+kovBGzO5nrRV/Ya7HdEzYrNp0oZ0INzV+0APmEVZNkizv9MRfRC2ZdqIA/UCrinT1GXs7A7d05BN27YNxIHwja8w0HX/4PgYasy2j8KJWlXf3LU4bJvE1eD0UgJOiapEXDDIYIDttc9/oLKZp2hgG93z669ryptXt0Wi6+PrgMHtsPByU42ZKh+o9lp/5vs535fjZKev2hYMVpO0IYynXJYLjycYi8VhX3RlWrky6FggacMzUnPEGyE7psbNmUjAyTmoxoO8B8aAnYM63sjMha7oH0kjKcebFoX1Ag7aIZPiRI2ZLbJF+rglNlXZSikwO2Lz5YIWcHkuNoxwBFQ5zNxXC5NJ2+ZTHg9Uu0C8DpQTyrgzUO3Ug3bHeTbi9rUCBc9XqLedr425lspH26WR2oKhaTYay0qgQD26n2RfXeg2tQIWyqf6x4kybavABjShTLsgEPU806xLgQDt1VRpFEe67yENWyedNrIjhHECDuoP8xv6sjI2xdZz9AnaQNdzWcXX7ZPnocB0mEWN2gvA2k97DdtPsDNuPMGiC/2csGF0nsEctXM39I7puRuF//G53g7Ia2AnUumNswPAJHYAGGsHTLuk7AD0Pdhca5/zcz92rH1Wacv2Hr7R8wXGQ3ZYIjvh+wL63655w7xUawadtxovcvT8lGMM8vprmcRbFp0vuRrzUA997AjWFL0uORuCbJJlHdIj9yoBd5S5MEjHPnSqNQmt1+Fc8cBDrJqHcgyDjbXjvU7A2XTt+m7bEeztCNZVs/ZDWdTYdTZL26O4TWaKKCDJwr9ysl/4p4NJSAq4oh8IDeh89fmxFGFf1n1c42mgaQLYuC/s6CdxfF/+IWXscN5UwOF8lqIyeuIt1CDenwNnTKHu/Zf+2kjmQesXP+Vag63rB+UKPJ5z1/HArarJ1UGLpU67FIM/w3yhr5SXIDEZMYExA+OIDCKIn231eVuJLh93O4gHdat78k0JOEViW0MZZnRuzV8P84OyuO/GoEfpW8Zcp21BjQX0c/UVBIOPA+O4+Og9Fpbx2wl+jFoBNjitwn6ccM5EAq5AT71vtOfIxwuNJogAXcZ6AQdctj3pvYw6Li4DzGHq2Vfz57m9F6Ut51hQZ5gTCdEKpLZQqe3Rc3BdjXt8Jhb6kabXeNxRL2GAxx+Hg+jtPrbfm6Jz5PPBbdRoLKhrm0o0NsXmV/15/Qs8NGFPYtPZIGwPUowTcNBuoTcsXU/dRnH71BPGrbOfzS1imxtmfiRsGJ1ndfMPBNW2+azthBFYcs5SO6DsC7FP1ANXl89l12n5r28HVlWfUPsMc4LaZzuH1Vxya8uGGF54ZwB+eFCATUjamLC8Y7cfyTYojNfwoamp1p/k/YktVP3Qor9DPe11anti/WDjJeamCo8FnNYHYbrOFoKA2/Lt3stDu+Rt5kwTBcQ87SlDjgfUJMQdELs23YIDT3j7WpVjaJpA0LBUgLk9f/lU+zFXLubRgX4CrBdwoYGsH8yxgAuuo/MGtO5q8pL6gTcCrsELFcWxfCrZ64mu8s5ZATcSnWArp/4MXL2AkzxaFptmW6xl0oM8hv+G5VFeIBM/ByGH4mNCYwZPysaoIuGjjat/6lWgg8HOwCaM41UFHBWG4/KvSyeEik8PbQs6pqGfRzuhB1cZLesBIeF4PKmXDQr5xHognxbfDtScg3BtvLX3ponTmHDORAIOjyHjWYnjobIrgTRlAYfKAPl6AWSQ8zJ7G+cTn+mpnxMpAYevqzlpxCnEvawdgeb/WqIDnqvKe8qrUi5C5F7t1UosAnObamFXD8RmsVXbvTKNMP91lUaqTzDjBBzYwIHZLs7ewXZUup7awxC3D0bZUhjbxpaCJyMtUr391GUPt7jVeEr0F51naQ/cGO89EWoQDvYF7AD2xtXZizruwg4A1j5XuRYQ0HbUPmtPMl2fiJjGD2dANF/8fdcVcDBe10kc/MA17l5q89Q8N+MXxhEdm25NQtAx5cNjAWcfgFLtSMumj134uTZu3s0QUUDE0gc9eWmnXQYVMXTQAE7ASZEYPFmPYSIBN6eNlT8TNM4DlzZANF+6iEUGb4yAU9s5yfrJp+0LPyDtgIPP1EsGHhfafhb6BJTyxKz8N3Lli9KOmA/iY0JjFhpVZxyVSEqIMIM1sDQcmIaAg7jBNgpmjIftsuu0LeiYrnvyTnmFqTGDeE17fa7jvEB2EW8fliLb0ttxKs6Ec+ZqAi6cC+Cl0mVvR4vPtARcnQeuZ85f3r6A016Mq7yVvrGvhRF8Dj1wIalFAMK6x5XzRGx8hbmTXpQmEXDeq5P2hOgzx5DGuHrG7YMJPSfUA5e2n3rdCL0fk3rgPEbIqbNoa7Vn0q4r4Orm+WXXafnpvLqKHbCAvbVjCtquzj6PFXB0HP05SNpwWt76Na8RCZ06D9wGvS9xL7V5oYBLb5lSgvU+CI8FXGoMOn4UAacmL220F/qwa2oyWqiIoYMGwEIDPsPeNqjk/r4UD+ZphDKRgDOuaTjrAemVZT4FAddScTsfB6JrXmIIro8RcPbwudq3h/Mgsn54CwLOM6gzPblfRJVHptLnIOA8Q3mYRe2H89Ztp88uWe8N1NWewxgcg2jTC6VeGMw5hp2+GB7rPLOL0sTvBvExgTEbcwgYtlPrrqkzbTX/smMqAo58DpnOGTiNPmPY2RmKPniMnsRn4LT3g95nhAwaT2D03Xm2PCceOD3m+/C/1JBB8mOqfs5cVcDBeTN7XgTGc9PEVfNdnT3ri5Epu00HjN/oI4yl9DGLcQIOiM7AoW386wo43L4pgeIFXEP1m+pH85SenyeMt8zbtrU+o6MXSxDWdp52dgciO8Hnw+J01FbNxdBspQKLKg17/kelgY5ipNKwWBuhz0OVYnTs7Q680KXqA96d466+x9TT2gSop130aPtg1NEKaEtjS+Gg/GUCDraMoXz2/BHYMBjTqf6i8wwLNTzH4XPSbtQIOCX6jOdf2SNiL8bZAZ3O1ewAzIHIDpjxkrYDbWVzrX32czs8Zwb2Of9oH77rBRzYB3uWUs3fw/RDOLUDkFcp7xt+jPtGrS2nQ5WmzidxBq7u/zuSe8cJODXWpX2haxJFnauUY1DZSjlX3HhPCDi1E2fSVXNBpmvb8XIBB97qrmoTGMc9FHeGiAIilLCKVCyImbJmUGqoiKGDxqZtP+M30eBtkf4/9LyAZjIBp9/CUouOZPO3aXjgGurNOfCYdZ9eTcABUD9VHjlhoX5NE+7eoD3PiRfEvxGa78PbqfWLlSqbWlQq9Sarq59sc/u2TvAGDnjYzJtz6qDroZ6AHfR2TxjfQ42ZbWPLds21UMzpbUp7DcJS2542LRpuBd44AYdfYojyHyM8J30L1TIEUSX7dPDahD1Z9W8VozcKKc2XvWA82TcAgdVH8Rk4nbZeGOy8c2Oqqp8zVxNwmeiaN8FhO7eJ0nFvgsIB4q0VEcybJ5v6ngtqJzSXCbjFV133pli+3xWr6K226wo43L4pgRIIuIZ+s8225fA//9am4zF6W1yK3E37tunckn9ztyxU+e09KfEFLzOUeyR9eKvQvIkIadj6XybgGnMrzn7AW8vY7rg3msvwrVr8Bh/UU+9SxO2D0f+IWacHtnQSD5z+bt6wvIB20XYp1V90nmFbEM5T/xKDwoq5WgHnX4CC61TAjbMDV3kLFVB2QKZ/NTvQUjYX4sD87b7y66mzz3C/tM92vI0TcDAe9EtAlX4rPZov/j7cD5vGo1x+SZ0nbbp6LJmwlX8GrmzZp83at7bpveMEHH6DFq9JMeF/l8DHFWIBF6fr5u0lAg63yYMWcAyDwYYMjOl2YNz0mThq8GYRNaGpgb7y/4H7frhULDDMLUHn2V1SZwcgnMa10PIzzD0RBTDMWKgxs09iFnp9loEnffw9uT1j+N5/yJoFHHNf0Ll216TsQN3W6vduB5gHRRTAMGN5SD88PS1+hB+zZwHH3BcPyabQsjPMPRIFMAzDMAzDMLNNFMAwDMMwDMPMNlEAwzAMwzAMM9tEAQzDMAzDMMxsEwUwDMMwDMMws00UwDAMwzAMw8w2UQDDMAzDMAwz20QBzAMH/tEk/d9Ftwn/Y0uGYRiGuXOiAOYBQ8XVXULLwjAMwzDMrREFTB39Q8iVqE7rfpzWk/oReGZyqKi6S2hZxjHz//Uf/Qj08n+5yN4uxHFugP2heoZhGIa5JlFAQGs3179xWZbqLyxqzUS8ALT4AXBf9q4Zx5O0v+TB9x9BwI1Oc9F7EYdPAyqqrov+XdOr/Sg9LUvIqsh3/Zh4SALuNpgVAZcXw+9+vjEMw3ynRAEeWMTkQtN7ar7PdeSiW4j+ZeIjEnD19/SLcCH7EQTcuPa4KVRUTZX338b+WD0tS0g7GBMs4GZDwEEffO/zjWEY5jslCvA87oqRXGic2HjakwY/94KuDrT4gQDU3hztvcPx9CLur9uw9tySKC50WLa1gu5pipWtoU7rZCg6v6e9eqEwaAUiEbZzS5N2vrvqwjv7xtN4UYiVOXuvFh0rW1mt6OodFjq9shDZ7oa7Dxbo+eewdaw9l6uPdHwId3Uu+qKl4jdFXpg2QvWyIqd/LNM4bLtyFqWOu0rKAlBRNVVuIOBwP0M72rptfBrpvpbt18T3zK3ocNkf+X4nSk+z6NqiPB2KthmXi697rt17rxddfDq2hv8soTzn/dg67IrVV0jAvctc3+Nyq/qQcqv+MeVeVXGLRLmpgGuKpTcwt+C+UubfC+Ju7GaunjDGFtE1VRZ7fVxbQXuaNIqTnns4c/1ixheUxbYdlGXjSZhXG7U5zqtuXjEMwzC3RhRAWPRGXuLFzRhu6IEr3WLSECVa6GDBcek+6YjRRdqLUSfgVj6GC+r8o3n1F/Lsv/RiUC3ub+BzWy5iQ7FZU+f2YSU6boFrqnS0uNUCzqcJbeiFL20PqFfTpovqZQWuy/N52K7zpDxAKKq2xTd5/5r5flZ58bV9pPsTPkMcul36+UyGnX0O07uBgEt74ConRpp/DkT1VQtgfc330+LWyPRHCLRx036fmxfz0E+PZZ8ddVy60PdVrgVRamzZPKEP/LV5sfm1HCPg6sudvfOCMVNC53IBF+Yt03zZl2luqrrRNOmYwGWBMbj+pYzbCsYNHkdm3Ov7kQfOiDosEJXIk2WxeUHb2ms4r9S8YhiGYW6VKMDzaqAWuf4rbZCbv8EWKpxnu+RA9w0FXAcJJriuvVShF8eS2v6pE3CNuZbogTfrQi6Kn+yCqcUWTVd7JELRQQk8GAYdX6cZlgnazX4O24OmYeulF+sRSqepRQdcf5nug0iEHW0HAuzbeyS6/vis0grC8L23LuBw3VrOI1nfH2Gai39rj1l5MnRi1gqcEC0u4BoeL0rcFfrFmup8INZx+ngMRwIuHF86jbjPqRDF4LhR3hAGY+Q59dTp/KDcKy4ebkOgnWgr+XDxQXsMi8N+4DHEAg4eSKAs+F5cB8gLz02cVzyvGIZhmFsmCnDAEzYY/SYKq1tMA24o4Ogi6wRcORL9rY7oIJYTadIFNsyjKQbHepHXng298OI0FX8tq2uXCTh636YSVvFirvOzn4mAk/Wi6UC9YrEgRfT/WqKzpxdj7CmxYEGlPWshVKxBGBViwN0IuFgIWQFXHvUT/UHTbIjN3Uzk57Ksubx3Tqc7/Jf05Zb2IKXGlhNwbjvb8GAEHD1H2HYeQQqMG9jeLQ/8/L2agKPn5XBedF7F+TMMwzBTJQpwLPyrhYLzwP2uz+nohU0uXFWZNtZXFHB2MQJSiyz2wI0TVBaIZz8v7ug6wOfmo3kiRuEN2KbY/Iq3OzHjBVwvx1uo4X104Q0FnPz8NrzWjNJIiIU5tDX1si/yD0vRPVhQ6W3SujdJ/fZqStjdhoCrkHCI6oYEHPRHnfDBzJtzhQCc1VRi4lkv2ELFpMaWE3B4bM0tie4x+j6RgFsQnaNwHKky1dQDjw/wqtIt1FLWpSk/r+6Fc0znX7rvUG6/lb6oyt17RvKz28vmO95OtUJRfTced7qFCmWxeZX7XhzivJrononOyTIMwzA3JQpAtET3xBxoNv9GBP6XG3g6QKSp7ylv3BUEHDz1jz52RGdnqL6nFlkr4NqH5mA6eFV2ByI78QsZBs4ejfa6yvtSno/EyHjg1OJ3mmmvzG4mquOuvudJWy2K1mOTn1tPw3gBp84qqW0jyKsr+vsjU9bxAk5tvZ4ORV+WEeJDvcp8GNUrEguyXXVeHZHJOnUT4jEQVX98Vufe7Bm4SKBVZ+rzxGfgyJk6CuS/IcUX9SZpQPAXYrjTEV30EkNw3XrBZH9AH+b7PVXX3h71/GiyC9tnXdV/gz9BPDX1uCx0Pw+PC5F/1H2YGltWwPXh/xTK+7qmbYvD0RUFXMPMiUKMZB91P2UiO5rMA6fTlOJPtk1vP1ciSs0xuD4H7aa3Pjtb+AFKX4f0y+OBK3fyYQDmoxynuq0gDb/tqkTZUV8MP8I81uc4bdtBWdx8N3kVp7qNbFlsXnRegQhsH5S39u9yGIZhmDiAecBQUXWX2LeWaZl+VMZtoU6LeAv19oi3UBmGYZh7JApgHjBUVN0lSrCkPLI/KGprtOY82rRgAccwDPPDEgUwD5iff/45ElZ3AeRLy/LD8XYohmaLWx3oL4Zi43Ei3hRhAccwDPPDEgUwDMMwDMMws00UwDAMwzAMw8w2UQDDMAzDMAwz20QBDMMwDMMwzGwTBTAMwzAMwzCzTRTAMAzDMAzDzDZRAMMwDMMwDDPbRAFT4Zdffon+VxjzffLTTz9F/c8wDMMwzK0SBdwIWMzpAs/8GNCxwDAMwzDMrREF3Aj2vP240LHAGODH5M1vxC7/l4uqKuM4M8B9/NJCflGJ8mD8z68Ny0q0EuGzR1sUn1qJcOYufhcY8rjr8csw90wUgGiaiVeJ6qJUf7N3i4l4Hrqo17Mtvsn04vCbs31Uie1E+NR4/021RRT+nXMG46A6i8ItdCxMSvNlX42v/k5H9PYyUeR9s2Cvinz3O1gQkYCbZe5DwD10Rqc5+v79C7j2F1zfyZlVAbf0dnDlexhmhogCHCsftXhbdmGrRsQ1o7gWuqjXc10Btyaqs8+JcM9tC7iq+ia2E+FXQorAs8Ga+/7tvfkLIuloW32GekwiFEFY2bTU/bJ88HltcBYIrlh80bbcdnnjtIN7SLkxdCxMRltkteLm/7V39qpxJN/f1w38og02cDDMDQhfwCNwIlDwZCscLIpWODCDErGBV2JhGRwYbWAGB6JXrGAMhlGwMAqMxoEYBYYWWIwCBQ0KGqGgQUFfQ/3r1EvXa7dGlmSPpW/wsadP1+upGtV3TlXPPJAFEQLuweKKkgcyXxsY5l83j2dVwH1NHgBmiMBQ0TuWAsK20XXxaTNIq/EX9Xp+UAH36qBWwEzPBju4KNlGYHcFHEF9OXgVprOxBZwt2siuhSER1un7cgoB90QKWN9G+HNhOtbZ6LJkm23fLueaZvhS2uZfJKy4krb8bGyll0Kw9VtS5Rn8ZaLF3b2U5YW0956Hdc3NLYo0Yn6fj600LZblYX3iD397mXX3J+Le+O9l1rLKW90eV+1Y/90ScO+oDrmQyUUtFWXk1Kcid8qYe7oq7Vc5S9/Th6f4Atj6pcsGxyZSvlr5ssPK4x4bnsp71K+tX8yHL8qnfTni7a8VcLzNw7VVWX4+lLa2aVt2mDjpqS263HVtXzJtTPe6bFHZacxI9CTiw8rEKUf49U3LEQ30mtpt9yla92XGEvH3K3XuV/Cx0/OB/E5t0vf02Ir+RcZWIuebHmPpFyngaI5qe3fJylPjAx97XPKzQeXD5DCr2jzeXrXaVD/O9hzTfTX55DyNzW9Cvx+Iwe+6LNNnna6ae7xsu0+ivWqOrDcIuMW/BlWZ47fLbn7V3yLPnHbHfGSLMYrq03tuS/t/SaW3x5p/sIr1B4AfiMBQ0XojF6HJ+1U2z6+Xt9Ub+rj+zIq/qMsF/6ISIUb8SAFnR4t0GleASZFhhIcvOiS2GLTzk2jRdcjXJG4i4tESZvoNTa9tcaTLcPIpxPaiatfOielLHSK65vRL4gs4apcvqnzsNop2iPS+356I6Jkt6EJfTifgAt8p/LkwPS35h/48Zf0/zB9wP6KRijRKQBBLPVZmAxUhlgvqcM0IlAm/Xlb3ypOkWgDmI2JRLMYnSoi052UaFTnT+eaW+MJ8JP/402JR8PeBXrAKyq/uUT66p8veOpLHD8R1IODKqozWHyOnfOesHPW1ZgHsf+xbom2RGSHUccrY/GTaIT+cmfJav9EiWi/gyqOt6tqPpixuT9j4NX/d7orzaj1btAgW+CI+YYmyy/xyK04LuLk5nvdKjxfn+aAae1/AmWMcLdEnUTevg/pkjz+NXZ2Ac88hyqMiJBZ1++zxc8Y2KMeNwNG1aQONhd5yrPeBA/dhWYRt9vvWO6ax1Pnrx7lpjon5zX3c0vVU87vFunzOxo7LuBE46XPdJ8qn20T12vlpXtTNX1u4zz+VffT76/iyxkeVgKP3Cr+v56GY61e6DjnWA/UBzRZ9APyABAYX65Noui0/hTdtE/iLOiEEUSC6PBFlCaibC7iNIGql8/sihu7Rtf6/ahsXN1p02VukQvRZ9cUEDfXla6NyeptU1x0IOBJVQX9dwi1UKVJ9MRZGD31fhnli/a2LcNrzQEdvY/hzpuLpCtv6mDmizJ5r9Ie+/8zNI+blW5nW34qlP846cqfncP/PlbBeziL/sEJpirOx+LBCtngfpMjx//DTwqajU5Rv0y7f3kINBJy9EHVEGXT+j/riR7rrFkDy2+b2kGV5wQpnoZSRmVg76P/J7oJXfr2AG66ZayfypOH1yP64UTRdb5BetcMIOJku26Px6Qh/Lqj8voDzyxb5I9vUcvzChZ7miu9b4Sv14aBpbH18Aef/bazme4MPbKhuf44Tft/c+V4/zk1zrG5+x3ypcfyv0vll1L0X6+bvmPx7mbHxezMmsfp1mXU+Int+zsu6coVxrI16nPyxBuAHIzA0QJ/09IIZx1/UCbmtJ984RkzdpYBzhYfJ7+c196hN9P/F6IC346K6pjQ3FnCBMLoh4qEIWWcg4G4YgRNtEW0M+35XEbhpBNz80jJbfh7HnzMu9Cm+VFGV2ws4/UlbiEO1JdSJROB0muyS+58eomirBa6YsGQ7sdgU4tL/w+8LOOepya8UcKEYiC+A9CQnbZ2mHweijVMLuG33LGujgFNCmBDi8mTo+oUL4yYBlx/aPpToskw/V4R4n/t9JKJeOv9DEXB1PrChupPI/PT7dlcCbui1h+Z3zJeamIAL+xR/L9bN37m5eZaeyaihjrrF6rcFXMxHZB8fych1y7JTWb7vt9bkhxd/rAH4wQgMFgtsdU1HLFpswj/d5//pP1AybO+H2f1F3cdsp04p4EjAXCvgXBuJDp3f3r516uTlHvwryxXbtyemLU0CLjxHZuoP7RIhYBvuE7qdroCTZ+V2Iult4gJORhf9M3BuXt+X0wm4u91C7bHRkb0lTwKuYKPf5b3S+ooJ2hK9bgu1b53xIhHQEq/nTZ622Qa1mX9qXot6eBp9hECW4eL/4bcX+RYXPPZC3j+VH17E9ZQCTp4Js7Y4f+nXLICrVR5x3d600tUv7KK91bYS7/9f1NfpBNzWkdu2iqW+8F0okFec7UMbX6hSftpKtW1TCTh1ltKuQ2x9RgUcCavIFuprs4VaN7Y+1bgKGgRcgw8cuA+dOa6g+dC4hVozzk1zjOY3tbfl1UXblTRn3S1MCflitbpeYYPM9bmkFWyBivdUbM54+cqrMevOhf11tlBrfFSNW9tdm6iN9lz38wxfhHYAfhACg4Xcyigui+rAaHVIVW8JeOfh/EWdRMFO9doWOvUCzo4U6bNltvihev16Khsv58uJiabZ5+zs83BCrFh57DKbBFxd9En4Qokf/wyc3iatxBT11RZOFIFTeW0BZ7ZDw/psbAFnt9ec+ZPpwocPvk7AxfxPhPNnGqTwyk9T1t8fszQrrLNl9IeYL6y7CetzAbHIhQQtyuM9+SmatjzNeStZTnGVi3v9jxPrnEyPZYcyOjU65eLwj3BhSq8KlYaEkk6zKBbKIhvLT+57I74oyPTNi7yMVPcpzy5fTI8nN47A6UV4st/nfuGC8Ko+gkF15RQR2x3xD1m0sF8v4Bbeur4sCmrXdAKOhHPKP8xpn9JXv+h8NEZlkcly98xXNIhtLDU2w8OJ+KoYsvsCjsRhwRfqwa+mvukEnOyTrntwmLH0jOZ/XMANz3m9x0MxRuNMRn9a6l7z2LpQv6iM4cc+axZw9T7wscdlQg/UkF2cgVRzdJf+9tofnuvHuXGOCVFURue3rk9GrAZsrHZdSJhN/qN5PRbX8iuAZJ/ovVP1SawPeTV/05P6+UvHFvR7liKjLat+3d80d7/CKuYje9xofLVI1w80pLwt1Ebyvf7AQx+2ZDSZxm+B9T4XbGDPdQBmm8BwK/xF/SFy868R4ULJiQT+wNz514jcFeG2zUOjbgEEcWQUMy7gAADgARAYbsWj+CWGm3yRr0h7fRTtR8CNYIb4c+Hb8rAFnIg+RrZ+QR3yLGX2If7QCgAAPAACw614NL+FyoVZ05m2u0Zs0cYIzgPeHxfXRBH9ufBteWAC7u2Y5Wep2CIaqe/36j6LpAMVnb2MjdS2mtiKP+v/ID/BBQAAX0VguBMeRSQOCEi0++MPAAAAgHslMAAAAAAAgNkmMAAAAAAAgNkmMAAAAAAAgNkmMAAAAAAAgNkmMAAAAAAAgNkmMAAAAAAAgNkmMAAAAAAAgNkmMNyan376KfiusMcM+cP3EQAAAADALQgMt+LR/BLDDfH9BAAAAABwC6yLp6vix597XqLxmfwpn7LI2XxYgIMvXB4s3k9pHVzc/c9MDTL6uayJY+seyZ/Qsm29z2TLgvzmfsHKq/r719LusnFRstFuwgb/JeH9WzDMeduPe4F9NlgQvhu89O0u2VXJFiL2u6Mj/BTa74+cz7F8vxPYbwvN6XQvYf2P/al8S9BPZKVvFwK7oXcvbQUAgBmH//NyaP2+pi3g1tnokv8hP+yyRX7d2SchN2HJs6CQCl+4fHPEj8fX/+C6j+zz9OmJL5TnZMez7wh73e+j+n6aCj4utJDatrwsWMHHZNmxlaz4tBnmj/Eu5f3NQ3sDyx+yG+epx11sZ1vAfT/od12Nn2ZLwLltuxn+h4+7AQIOAPAomRNCYfx+ky1v0+JuCbjXY/EHt9fWiTfFdfZh2S+kwhcuDxESfDsRO4nHi9FGaH/ylQKO+5sE9KZlIwE9PipY/5ltK9n4tZ+3hq8QcFK43yxPPRBw0wABdxMg4AAAjxLrQizuRsD1jsPtOhGxygZ+IRW+cHnyZENFq3Zk3osDJ0plIn9eFExE0uS9naDMEFOOrMO+tzG6qOqwy6pLL9uo2utF2nZOmttDeXwb4ftpWlpvxkYwP+vLhardY+VRV6XpsvK0L7bwaLzS/T5LthNW8HZ0VBlSgKX89QpLPlE0rRBpkr87rMVFenE6Yn1+PT4rgvrnnnXY4Lio8mytLbBFmidFxsa0FbYvBeFwraXy8MU0y9jq07AvK3/yOrdHrDge8P+3WOeZEnBnKZt87LP+x0y0e1N/YFjqVfUMPues4H1u+e1T/cvOMjZ6rfzE86VFWeWjMdH57LYne9y3p3IuU71FNubtGoi+jl/L/lDZ9H5Y2ZN+M/XyDzMnifA7CRptJ19MjnM24L5KqW/WPVF3nrLhbsKGPA3VGROv5KeM2qP8pAVcWsgxID+Vl6PKT7R9Tv1v6TJq/SbLsf2it36pn9R/avc4o/GOi7Swbcanom3BfNCssE1+n8oVc+/Plcq3un7qB83FZHfEMtqy/13l5eUP1Var3oKlMvIr/beKz7mTlF/nwi76xt8TftsBAOCBYV1MK+DyoV9IhS9chIArzfmwgwstmOSWo0m3Y6JXrw5qI1nXs+EIMrvusE67PcZGffzyb/y+n9+H0se2UX0/Tc8CK6/G4jWdf+squ46I0cKnFzcHPpbpO/naCDhpt6Np6x8Llm4vR4WRxo/A+XPCvd8TwsYvwxCJwNnz6Y9R1e6JVw9FhfQ9G+GDNXNN+Zwt5bVhlS92VnBhd8JGf7jlaX8ZkbHAEi7et5Ro2joyr10BV7LJthYvy0JwaCHt+43aGRNwukw/AqfLIUj8mT6F/bfLavSbmju+X6aNwJHv/H7588XGThsKODtPV8yjFr22BBz1bT34cCDnnEhb1ROvHwAAHhDWxbQCruHTrS9ctKAKRI2IsF1E01HEbMdPPzWegPPqpgia+/BBTMCZSJ1//6JsFnB1ETrbR9qvMXx/Sp9T5Edup7aUTZ6NkwKh2mJtL7DR55RNzmUEZRoBN7e0Jeu+zNhKsDDa+W0B5z5YIcvUbb9uOysi4GzBR+f+1H3qo++fWNnUvqTa5m/OR5GrWH4/vS2Q9fuhxfs5fiPFmS3a/AicLahprHV+32+U7yYCrmXdtwWWOJc6Zf/nnq6wMZ8jRSHtlYDz/DKtgJO+a5oPLrY9FHBqjgo6QtgL0WoJuM4HKRjz46Hlj3DO1dUPAAAPCOvCE3C0YNEfQh1p0Gfg0nf+9ojBFy7TC7jrRdB0NAm4jSBC5gs0kadBwH37CJwUOV1voaRoXO+NPKOobbbIam1PphNwFpMrN8qjCQVcLOKiIzjhYuoSEXC2iLEEHG3VhflDbCGg89U91OFHmgh6SMOOwDWVLd4fXCjbonN6AeduUd80AmffdwWc++R4nd/EB4crM4eobyYC54owivDVjeN0EbjQz8RtBVxFe1mUJf8WhXPObxMAADxArAtPwM21t9j4iv5Yr4uvDxF/ZIsx6wpB1xELUvpu0SnQFy61Ao62SevEEBd3egszBomo+vt3sYVaL+DqBJrGL18TcfzUbH4q2OS0dM4ekrjOxNe7mEXPXoT7p00ROLO4zT+dr17TFqHeorXxBRwJj44V8aHzZqZt4WLq0mPlZyNamgQcRReTJT9/iC+yxNevWELFhoQJPVHt2H8dCEEW2OfCssXW5YeB8yFmWgHn1j0vxqFJwBk/3UzA1flteF6a7eq2jOgaAWdF+JQ4qhtHp23Pkmvmg8ttBdy8F2mU50PDOQcBBwB4BFgXvoATtNhEHcYuzr0/sLcRcAqxiClsUWYePAgF000EnI66ibKcBxLobJ6pmzBtqhdw153PCx7GUEQcPz1t2uYsvCjRgmiz/URwd19GQ8qrnM2/qzkDx8dTb0PRVnjnHynoiPT9elh3ld+N2qVqm5bqWnfEQriY+kwuKd+E9Z83Czii+g7Cq4IN/16NntXzRRYx/0IemKd8NG9NvnmW5artRc7FmIzUrW6PuV36gbbntn5zH2LQ5cqHGVxxMK2Am5tbZLnauswOk8Yt1NbaoPLTTQUcEfVbe5Ul6uGF0d/LTgSO7uVXah7sdRu3UN22SVv9fHCxffc1Am5k9UuPUWzOmXp4OYVdLgAAPBgCw634+eefA/HybdkJnhy9ayhy6Eft7uV74MCDRgi5hq/kAQAAABoIDLfi+/yU1gbbUa/p/FzTLyLcCeorTmybjPLFo2+E7yfwyGlTBDtjg18j9wAAAIDrCQx3wvePxM0G5AffN+Bx0v1PbV3T9uTZOLodDAAAAExJYAAAAAAAALNNYAAAAAAAALNNYAAAAAAAALNNYAAAAAAAALNNYAAAAAAAALNNYAAAAAAAALNNYAAAAAAAALNNYLg1P/30U/B9aOBu8H0NAAAAgEdJYLgV3+eXGB4P5F/f5wAAAAB4dFgXT1ejP4xt3wvsHr7gANezMbpwba8Oan9TlfB9fiOerrCtPfMD9vSj4PreNOP7TXhH7ctDO2C9Yxq3+x2nYW5+cB4AAMDMwv95OTQLui/gvHuRAhx8sXE9G+KH4ZsEy8zw7xf25d+I/Rr830114GLtYrQR2Jvy+D6fltYaH8tiwvov5oN7xDTje184dT8CAfe1/ZtVAZeWN88DAADgVswJkTZ+v8mWt2nhDAWcfS9SgIMvNq7nMQu4DXZwUUb7vnNSsoNXoZ3wfT4ttDD3lkK7ZprxvS8g4KYDAg4AAIDCuhALZ80WqroX2D18sWELFRIyYbQpLuC+VFE/X/xsVHa3rDq73KIU9/x6uCDTeQKxVN37wnYsWyXgXh04bavqKI0gs/sQa5vwCW+TU6+FU7eF7/NpKctJYHPvm/EtqL1FxpLthOVX1HYjOOhen9uT7QHL9jvSvtQT6cd7CRt8zllx1BU/1t56Pa7Sj88Kk17zrMO2+L2ylHUlf65UAq7MU1FHygXFZHdR5WkJP+YnQ5bsjkS+wa9hX3Q7qT1UbnY6YB1uW6SyVTv7+6no23CtpfL0eLkpS1UeMWYnibhHoqY8S9nkY1/co7LXdV1e3ykf9Z3u2fUle2PehhW2KcouZH//Jn+0WGc/r/o0KUrTJyr7Kmfpfl+0tyhoLGLvQ/JLIdvH6xm+DOsP++uOs/aREXAtcb/43BPX1Ebqmxh75Xuyr/zJ83K76M/2VqRtAAAA7gHr4p4E3AUtEkqo7JxceGIpIuC4UKqEDgmpkx11b0eIIp2WytJ5bDvVp+0UySpLlc4u9wkJJJPfFmMyj7qmLU5dvxZwZOP3d1R6XZbsFwlJV3jZZdtQm32xaUP5YhE/3+fTUl6OAptzX4/vMy4azoes01b3uIhIuXBYqdIZITj/lMTAgogMJVV0j8QEF1bP51jvM/lSp2+p9A11E2KulVb9fVZmA/n65ZDlXAS2VNoJiUsuFv3y5n4diD749vTKKleU3TNlcwFnC9X+KbVdihQh4EpzXnDzU8HGr+Vrv+8kdKjv1AYSNk59CicCR30qjeibW0qqPlHZtuCi8uLvw54Qm7qMeVVnY3+Vj/z2aQFH4q847rFFZac2ku91OvK9fo0IHAAAfHOsi3sRcDuNIiUm4GwBpq+lkJECLixvwxJ5T5xImRZjfoSPImY7Nde+AKugckcHbl2RskTkzUpTJ+DqBFpdORrH584ZRYs8FC/TRuBIgPSfeff5+Kdv5esxiZnLTGyti3tKgPhtEIv90laVfuVpWKdft67L32LU9+UWok84LyndZrSe0AdUhnzdcwSKFpL0Wgi4YxmJEighSa/r+i7aWiOa7f7V9Yneh1S2na9pC1VGSkvWpyhmVU99f+t8RH0VfaqErcnno/9WQMABAMA3x7q4DwFXc0jfcL2Ao4XCFzp6S7YqIyJ0fOSi80W89kUXCT193Sjg/pXl2H3yy/Ix7XQxwjQO3Y/5zvf5tEzKeDRIo8d3YXfCxm/cSFkVVbJs8y/6Uig+l5EmvzwfES2LCEtiWgHXPSpDcRmB0vntleWE7dRRtq8VcHV9pzaYsv06Tf9kulBoEX7ZMirY/D5cfT+p2tbU3zofiQiciromv5h5QG2s8z0EHAAAfHOsixsJuA6jLaX0nT6bJPHFRkygXXefIk92mrigch8A0MKsCXlOzWyn2uKJytKvY4LRzqPPu/n2IL1Vnm8j6iJsdr5YucHYTEnnv5wVZwO2XhMJq8b3WdK4hWposfJqzP9fYYPM3kY0zD81T7wmFA0V6cN0jmBrEHCtN2NnC7WO1h8jsf3n2wMR622hfo2Aq+u7aAPPr7cgbWxhRX2i61YkHdVrly3OrEUFnPVkcdtswTb1V/vIb5/eQpVPLafVgy/URsc/FhBwAADwzbEu7kXAEXLr0xUk5sGGCm/bUeJ+R5oWT6G4MQ8xEJUgVOfV/PIJvb3qpPfrscWlI9RkfUF61Wb3nN9Odc+JqKkHJex6nTw14i4Ymxsw/yJho1N5GJ0oLo1Qssd38fc+S88LkSY77LN1S0Tk4iA9p8idxX98psq9Ktjw71UhSCvOnMgAAAnNSURBVDr/pFX69P16IBY0W4cyb/Gp2yjgiO6eKdNvm83qthRGou4Pm2xB2XW/6OEAym/yfJ2AI+y+F+epJcbmWZar+ri/dBs6HybSdqrqby87frX7pNubn40btlA7rFBbqFS/fa++v9JHun3aR/ZTqOIcXKmeXuZtJN9rn9pltdYGqo5JtaWu+woAAOBeCAy3whcb4BqchzQMtBj6No3vcwAAAAA8OgLDrfj5558DwQGaCcQafUVJRNQR5F/f5wAAAAB4dASGW4Mfs78/fF8DAAAA4FESGO4EROLuFvInfsgeAAAAAIrAAAAAAAAAZpvAAAAAAAAAZpvAAAAAAAAAZpvAAAAAAAAAZpvAAAAAAAAAZpvAAAAAAAAAZpvAcCfga0S+DnxdCAAAAACmIDDcGnyR7+3xfQoAAAAAYBEYbgUib3fDN//JrHcpG76M2H8QyrJg6duFwH5f2D/4DgAAAHwH5Iv+YcaKsuQLYcp61c0eS4WtZMVlIf5P3y36BTj4QuRb8UW1M/hd0Rnh4ILa9sWxifbW/OYp4ft2Kl4OWc7LTbYTNjxMWXbJx+5zjy346XxmScC15bzrWLaF3Qn314T1n7m29F0rzP8NgIADAADwnZkTi74WP4GAKzI2r66H5/x+PnQWVh9fhFz4gurVgWMz9V5E012MNqJlRsXav19C24xA/Tt45do2RheN7fV9OxVKwBnbIq8jZ8MXkbQ2syTg5lqsd1yywXNjo2v6gDF+7dpsQfctgYADAADwnbEu+CLuCjiP6+7PTSHghMi6CIScD0WsSLw5wu46gXbd/e/EzknJdiJ2AfkhIlIJ37dTEQg4ub04+kO+XvxrwNJzGU0tzlOTzhNwg+OcFVdcJBc5W7TKav3SlfarguWfE2P/LZF2Xm62t17Zk8OM5SJ9zlbbphzdBip//HbZaa/g+YCVx73qmtIOMvkBQttI0Jn7edV+MUfby7JeKv9vUz71X4t/u17RzkLZt1dZy2rL/AvTt/yox5bnXAHX2c+5fcvxk0C8X3KWfM5FXvHBp70q6hJ+Okwcn4zPZDryVVUG9UO1yx8LErD2hymKWub7HfFa+GNt1dTLWd0esyyXfjd9bwm76NvZmCW/yYgmjWe0PQAAAGYF6+IagZZwIVKeJI3bcb4Ioa1Nx6YF3DVi60JFrGyRR0LI34YMyw7L1JGu8uKAbcTsHDs6JtPtyHvWField9LptnAR9uVfU54faWsSqk+ebIj6QvsdCbh2h5WXI7aurkn0FBlfqLe5kMspoqW2IG0Bt9TjYiFj472EDbj4KI66StB0hHDRduqrmAu/DljGXw+2E15un5WflfCiurmQmOz3Wf/jhJXZgK1we+v1mBWnI9bfJpFQsEyJDpcVLhzG1TXNSxJKZZlZtsJ6bQu4jKXHhSg/E+LHpKP+k536X9VL/eVpssMBS3ZlNFoLIZ2H+kzb0tnpQAgiI+Ba4n4g3ggl4CbvV90oNok6XpY4ssB9ItJyH5Z5Kvw3PDaCachFa348lL7KClZwUavruk7AZVle1SsjsXrsEzbZk+mkT6VPJsJX0r80nrH2AAAAmBmsizoB115mW0f0h75wIhMxfBFCkTT6X4gbEkNCZGkRpkSSJ6yEqFHCifLtKLvYOm04MxYTcJSHxJW4boj6+du6Oo84u6YEVpOAs/tAotWOqjWKTlWfbyN8306FEnBamOaHJopFZ8Z0JE5D4y1eawH3rM8mpRvBo/LSd2FdtPhTnoV/6HxaaYkFYpONLpXAU1C5JDDWPxYs3V6+di5VEbbnXGx9oIhRl42vSpmv3fMidLaAo+iTLsfKI+6Fc5ja5dgsEUx9HPzqpidIwC3+NRLplq0omoN4P9m+3GTlad/4pJ1UviYf5vsmclml1wJPIc6kKoHcLOBKNtnW5wOl8Cbx7JZP6exzhS3xIY3KlCLWbw8AAIAZwrqICTgRnZCfxiOZA3wRQlEzimZ94SLmS3khhVwk4iSiaxHRJkSesosHFSJ5KyICTgsZG31PPlgQ2klw7dhpphBwtmCz8zjpaqgTlbZfl58vR/n//887xO9E4FbEtqMWICRGxv/ISJJhS6bVAs56CMJma22BtdaGLONiKD+lyEzC+p+NaKLFf3QqoznyQRf5IIJfTvLniki/8mbA0rOClVcZF1vxBxG2jkrWay+w/qkRKlqECmFlnZELtlCrcqR4MUJnXtbL26br9becddvptS+SNCISyaFIpX+vQkXg7HKLk2HgE31/YS1Rc1FHDHn6T5tBveW53Eb22+ZH4MzYmP74lMWEDb32SKHXirQHAADADGFdBAKuI7d8+ILRqYsyePgiRAg4ElZc0IjXNQJOCDUVxfKFlRZUsSc5HaICzogxF4r+mbLcCNztBJwQmlaksLHN4v71Am5q/C1UekDlJBHbbssfsiACV6EFHEW7ahZ7Egzl1aS61hE4Ow2dkZNRPRn5atpuJyZ0tsw61+aUxds0fuOJD96+fL8rhKkdUZpewEnmX/SrB3KaInDdI/dhCo3YQl2ih3y4SP0lLkBDAdd1I3ARyH8kDHvi/VYTgTvqitc0HvaHLWpzXMDJsaCze359/pO9Pm57AAAAzBDWhSfg9PkYH7Gdpp9ctbaxCF+ECMGmn8CkrUYlbshuix4Sd3rb0n8i1QiijerhBn3POW8WEXBS9HlPuBJq2zOWr07AGaFGEUVLTDoCzghRXV5dhE1yz2fgOCQyyoLOk7Wk/8XZpkSc98r+U2e9rDNwFGmjg+vpfp/RGag8k0KHtj4pvzwvVYgzVpRHzJNzVeZeKkSKKNM+W8bvZZdyboknTFW0R5zJ86JMhmU159zor7S5UaFpBVxBB/V5vXQmj+ptkT04A1dYX5cjfTbcle0Nz8BJ4dRb8ts+FxFwaix4+VTW4CN9zYvsmxDDVAf3Hz18oc+50Qco+wwcCTTRZoLeg1d0nq7Phie5EN5xATenziPKsii9PgPXO5ZjKsZjbySikyI/H0+/Pb3PMmIa9BMAAMD3IDDcCl+EPAoaniRtvi8F6U5gl/i+BQAAAABQBIZb8Sh/iaFWoBkoylE9TKGQ0cl4dO6b/xIDAAAAAH4kAsOteXS/hTqFgJPRNncrt+mJWt+nAAAAAAAWgeFOeJSRuDuA/Pa///0v8CcAAAAAgEVgAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAs01gAAAAAAAAM8z/AdDjNV3R3UXtAAAAAElFTkSuQmCC>