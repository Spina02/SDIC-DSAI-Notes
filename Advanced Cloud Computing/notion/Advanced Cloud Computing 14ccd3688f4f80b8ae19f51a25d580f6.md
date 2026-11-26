# Advanced Cloud Computing

## Networking

### **Network structure**

- <u>**5 layers**</u>
    
    Protocols and their implementations are organized into **layers** to simplify network design. Each layer provides services to the layer above it through a defined **service model**. Layers rely on the one below to perform tasks, such as adding reliability to data transmission.
    
    ![immagine.png](UniTs/HPC%20and%20Cloud%20computing/Theory/immagine.png)
    
    - Layers can be implemented in software, hardware, or both.
    - Application and transport layers are mostly software-based; physical and data link layers are often hardware-based.
    - The layered approach aids in modularity but can sometimes lead to redundant functionality or need for information across layers.
    
    The Internet protocol stack consists of five layers: physical, link, network, transport, and application.
    
- <u>**Encapsulation**</u>
    
    Encapsulation refers to the process where data moves through the layers of the protocol stack. Each layer adds its own **header** to the data (payload) from the layer above.
    
    ![immagine.png](UniTs/HPC%20and%20Cloud%20computing/Theory/immagine%201.png)
    
    - At the sender, an application-layer message is encapsulated with headers at each layer (transport, network, link).
    - At the receiver, this process is reversed, with each layer removing the respective header to retrieve the original message.
    
    Routers and switches only handle lower layers, while hosts implement all layers in the stack.
    
- <u>**Addressing**</u>
    
    In network communication, addressing is crucial for ensuring data is delivered to the correct destination. Multiple types of addresses are used at different layers of the protocol stack, each serving a unique purpose.
    
    ![immagine.png](UniTs/HPC%20and%20Cloud%20computing/Theory/immagine%202.png)
    
    - <u>**Hostnames**</u>
        
        Hostnames are human-readable names used to identify devices on a network. They are converted into IP addresses by services like DNS (Domain Name System), allowing users to access network resources without needing to remember numeric addresses.
        
    - <u>**Ports,**</u>
        
        Used by the transport layer, allow multiple applications to run on a single server. Each application listens on a specific port number, with standards like port 80 for HTTP and port 443 for HTTPS.
        
    - <u>**IPv4/IPv6**</u>
        
        IP addresses, such as IPv4 (e.g., 192.0.2.10) or IPv6, are used by the network layer to identify specific devices on a network. Though hardware-independent, IP addresses can be shared among multiple devices via techniques like NAT (Network Address Translation).
        
    - <u>**MAC Addresses**</u>
        
        Each network interface has a unique **Media Access Control** (MAC) address, which operates at the link layer. MAC addresses, like 00:5b:87:9a:4d:f4, are assigned to devices and used for local network communication.
        

### **Application, Transport and Network** Layers

- <u>**Application layer**</u>
    
    The **application layer** is the top layer in the network protocol stack, where user-facing applications interact with the network. It provides protocols, such as HTTP, SMTP, and FTP, to facilitate services like web browsing, email, and file transfer. This layer handles high-level communication between software applications and enables them to exchange data over a network.
    
    ![immagine.png](UniTs/HPC%20and%20Cloud%20computing/Theory/immagine%203.png)
    
    The **Domain Name System (DNS)** translates human-readable hostnames (e.g., www.example.com) into IP addresses that computers use to identify each other on the network. It acts as the internet's phonebook, ensuring users can access websites and services without needing to remember numerical addresses.
    
    A **socket** is an endpoint for communication between two machines over a network. It combines an IP address and a port number to establish a connection, allowing applications to send and receive data.
    
    <u>**Opening a socket**</u>
    
    - <u>**client**</u>
        
        ```java
        # Socket creation
        clientSocket = Socket(AF_INET, SOCK_STREAM)
        # socket connection opening
        clientSocket.connect((server_name, server_port))
        ```
        
    - <u>**server**</u>
        
        ```java
        # Socket creation
        clientSocket = Socket(AF_INET, SOCK_STREAM)
        # socket start listening
        clientSocket.bind(('', server_port))
        clientSocket.listen(1)
        ```
        
    
    Socket cration requires parameters to configure other layers:
    
    - SOCK_STREAM = TCP (transport)
    - AF_INET = IPV4 (Network)
- <u>**Transport layer**</u>
    
    The **transport layer** is responsible for end-to-end communication between applications. It includes two primary protocols:
    
    - **TCP (Transmission Control Protocol):** A connection-oriented, reliable protocol used for most types of data transfer. It ensures data is delivered in order and without errors, making it suitable for tasks like file transfers and web browsing.
    - **UDP (User Datagram Protocol):** A connectionless, unreliable protocol typically used for applications requiring fast, continuous data transmission, such as audio and video streaming. It does not guarantee delivery or order but is faster than TCP.
    
    <u>**Parameters in TCP vs UDP**</u>
    
    - **UDP**: Uses only the **destination IP** and **destination port**. It is simpler than TCP, as it does not establish a persistent connection. This makes UDP faster but less reliable, with no need for tracking the source address once the data is sent.
    - **TCP**: Requires more detailed parameters, including both the **source IP** and **source port** in addition to the **destination IP** and **destination port**. These allow for two-way communication and reliable delivery of data, as TCP establishes and maintains a connection between sender and receiver.
- <u>**Network Layer**</u>
    
    The **network layer** manages routing and forwarding of data across the network. It ensures that packets are sent from the source to the destination, potentially through multiple routers. The network layer uses IP addresses to determine the best path for packet delivery.
    
    ![immagine.png](UniTs/HPC%20and%20Cloud%20computing/Theory/immagine%204.png)
    
    <u>**Sending a Packet Across the Network**</u>
    
    The process of sending a packet involves setting the destination address, forwarding the packet through routers (using L2 addresses), and mapping destination addresses to link interfaces. Routers use forwarding tables to determine the appropriate path, ensuring the packet reaches its destination.
    
    The **Internet model** (in the network layer) is based on a "best-effort" delivery approach, meaning there are no guarantees for timing or the order of packets. Packets may arrive out of order or experience delays, but the model prioritizes flexibility and efficiency (other controls take place in higher layers of the internet architecture).
    
    <u>**IPv4 Datagram Format**</u>
    
    The **IPv4 datagram** includes important fields like the version, header length, flags for fragmentation, source and destination IP addresses, and other optional fields. It allows for routing and addressing across the network
    
    ![immagine.png](UniTs/HPC%20and%20Cloud%20computing/Theory/immagine%205.png)
    
    The **IPv4 datagram format** defines how data is structured and transmitted across the network. Key fields include:
    
    - **Version** (IPv4 or IPv6).
    - **Flags** for managing fragmentation.
    - **Source and destination IPs** that identify the sender and receiver.
    - **Upper-layer protocol** (such as TCP or UDP) used to transport the data.
    
    <u>**IP address (IPv4)**</u>
    
    An **IPv4 address** is a 32-bit number divided into four octets, each representing a decimal number (e.g., 172.16.254.1). The address is used to uniquely identify a device on a network, typically paired with a subnet mask (e.g., /24) to define the network range.
    
    **Classless Inter-Domain Routing (CIDR)** notation simplifies IP address allocation by using the format a.b.c.d/x, where `x` represents the number of bits in the network portion. 
    
    - <u>**Example**</u>
        
        in 192.168.1.0/24:
        
        - The first valid IP is 192.168.1.1.
        - The last valid IP is 192.168.1.254.
        - The broadcast address is 192.168.1.255.
    
    **RFC 1918** defines private address spaces reserved by IANA for use in local networks. These include:
    
    - **10.0.0.0/8**. (10.0.0.0 - 10.255.255.255)
    - **172.16.0.0/12**. (172.16.0.0 - 172.31.255.255)
    - **192.168.0.0/16**. (192.168.0.0 - 192.168.255.255)
    
    These ranges are used for private internets, often behind a **NAT** device.
    
    ![immagine.png](UniTs/HPC%20and%20Cloud%20computing/Theory/immagine%206.png)
    
    <u>**DHCP**</u>
    
    **Dynamic Host Configuration Protocol (DHCP)** automates the process of assigning IP addresses to devices on a network. A client sends a DHCP request, and a DHCP server responds with an IP address offer, along with other network settings like the subnet mask and default gateway.
    
    ![immagine.png](UniTs/HPC%20and%20Cloud%20computing/Theory/immagine%207.png)
    
    <u>**NAT**</u>
    
    **Network Address Translation (NAT)** allows multiple devices on a local network to share a single public IP address. It maps private IP addresses to the public IP using a translation table, allowing internal hosts to access external networks.
    
    ![immagine.png](UniTs/HPC%20and%20Cloud%20computing/Theory/immagine%208.png)
    
    <u>**MAC Address**</u>
    
    A **MAC address** is a unique identifier for each network interface on a device. These addresses operate at the link layer (L2), enabling local communication between devices. The address `FF:FF:FF:FF:FF:FF` is used for broadcasting to all devices on a network.
    
    <u>**Address Resolution Protocol (ARP)**</u>
    
    The **Address Resolution Protocol (ARP)** is used to map an IP address to a MAC address on a local network. When a device needs to communicate with another device within the same network segment, it sends an ARP request to determine the corresponding MAC address.
    

### **Debug Tools**

Debugging network issues often involves using essential tools that provide insights into connectivity and traffic behavior:

- **ping**: A simple yet powerful utility to test the connectivity between two hosts. It sends ICMP echo requests and measures the response time, helping identify reachability and latency issues.
- **traceroute**: A diagnostic tool that traces the path packets take to reach a destination, revealing intermediate routers and potential bottlenecks along the route.
- **tcpdump**: A versatile packet analyzer used to capture and inspect network traffic. It is invaluable for diagnosing complex network issues and analyzing protocol-level interactions.

<aside>
<img src="https://app.notion.com/icons/view_blue.svg" alt="https://app.notion.com/icons/view_blue.svg" width="40px" />

<u>**Take-Home Messages**</u>

Networking is built on a layered architecture, each serving distinct purposes. Key points to remember:

- **Layer 3 (IP)** is foundational for routing, ensuring data can traverse different networks and reach its destination.
- **NAT (Network Address Translation)** plays a crucial role in conserving public IP addresses by enabling multiple devices to share a single public IP.
- **DHCP (Dynamic Host Configuration Protocol)** simplifies network management by dynamically assigning IP addresses to devices, reducing manual configuration overhead.
- **Layer 2 (L2)** focuses on local communication using MAC addresses, enabling devices on the same network segment to exchange data efficiently.

These tools and principles form the backbone of effective network debugging and management.

</aside>

## Containers - Deep dive

## Namespaces

Namespaces are a foundational feature for creating isolated environments, commonly used in containerization technologies like Docker. They allow processes to run independently of each other by isolating specific system resources.

Each namespace type provides its unique scope of isolation, ensuring that processes within one namespace cannot interfere with processes or resources in another. This section delves into various namespace types and their significance.

---

- <u>**PID**</u>
    
    The PID namespace is designed to isolate the process ID (PID) space. It ensures that processes in different namespaces can have the same PID, creating the illusion of a standalone environment. This isolation is crucial for containerized applications, as it allows them to operate as if they were running on a dedicated system, even though they share the host's kernel.
    
    When a new PID namespace is created, the numbering of process IDs starts anew. The first process in this namespace is assigned PID 1, just as it would be on a standalone system. This first process in a namespace has a critical role, as it acts as the parent of all other processes in the namespace. It is responsible for initializing and managing the lifecycle of these processes, ensuring proper resource management and cleanup.
    
    In a typical Linux system, PID 1 is associated with `systemd`, which performs several key functions:
    
    - It acts as the ultimate parent of all processes, ensuring no process remains orphaned.
    - It starts necessary system services (daemons), such as logging and networking services.
    - It handles system runlevels, shutdowns, reboots, and other critical events.
    
    However, in the context of a container, the role of PID 1 is somewhat different. Instead of managing an entire system, it typically runs the main application of the container, such as a web server (e.g., `nginx`). It also assumes responsibility for:
    
    - Managing child processes, such as worker threads or helper applications.
    - Cleaning up zombie processes, which occur when a child process terminates but the parent has not yet retrieved its exit status.
    - Ensuring that reparenting (assigning orphaned processes to a new parent) is handled correctly.
    
    Challenges arise if the PID 1 process within a container dies. Unlike in the broader Linux system, where orphaned processes are reassigned to the global PID 1, no such mechanism exists within the PID namespace of a container. This can result in orphaned processes remaining indefinitely, creating potential resource leaks. To address this, many containerized applications rely on lightweight initialization systems, such as [s6](https://github.com/just-containers/s6-overlay), to provide robust process management.
    
    ---
    
    PID namespaces isolate the process ID number space.
    
    Processes in different namespaces can have the same PID.
    
    functionalities:
    
    - suspending/resuming
    - migrating the container
    
    There is a mapping between pid inside and outside a container
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine.png)
    
    - <u>**PID one**</u>
        
        PIDs ina  new PID namespace start at 1, like a standalone system.
        
        <u>**In general**</u>
        
        1. kernel is loaded
        2. runs a user-space program (first process): PID 1
        
        This program is often `systemd`. It:
        
        - is the parent of all processes
        - start daemons
        - manages runlevel/targets
        - handle shutdown/reboots/critical events
        - <u>**Typical process evolution**</u>
            
            ![immagine.png](Advanced%20Cloud%20Computing/immagine%201.png)
            
            - When a child process ends its execution before the parent process, it becomes a “*zombie”*, and continues  storing data till the parent equires them*.*
            - When a parent dies (or is terminated) before the child process, we have “***reparenting***”: the parent of the parent process inherites the child process.
                - Every process has a parent (if no one is specified it is PID 1)
        
        <u>**In containers**</u>
        
        PID one has different tasks:
        
        - Running the primary application (eg. nginx)
        - acting as the parent for all other processes (eg. nginx worker)
        - cleaning up resources (e.g., zombie processes).
        
        <aside>
        <img src="https://app.notion.com/icons/view_blue.svg" alt="https://app.notion.com/icons/view_blue.svg" width="40px" />
        
        There is a common mantra in containers:
        
        $$
        \textit{One service per container}
        $$
        
        This makes easier to manage the needs (also hardware) of the different parts of the project.
        
        </aside>
        
        - <u>**Process evolution in containers [problem]**</u>
            
            ![immagine.png](Advanced%20Cloud%20Computing/immagine%202.png)
            
            Not all the process in a container has a parent process;
            
            If a parent process dies before one of its child, the child continues living as a zombie, and it can lead to different problems. 
            
            <aside>
            <img src="https://app.notion.com/icons/view_blue.svg" alt="https://app.notion.com/icons/view_blue.svg" width="40px" />
            
            <u>**Note**</u>
            
            A PID ns can not be destroied if it has prcesses.
            
            </aside>
            
            If your app dies for whatvere reason(killed, crash) there is no more pid 1, reparenting can not happen in the ns.
            
            The ns will exists forever (until reboot), no longer usable
            
            if your app is poorly written/has complex dependencies use an init system like [s6](https://github.com/just-containers/s6-overlay?tab=readme-ov-file#quickstart).
            
    - <u>**/proc**</u>
        
        The proc file system acts as an interface to internal data structures in the kernel.
        
        It can be used to:
        
        - obtain information about the system process
        - change certain kernel parameters at runtime.
        
        ![immagine.png](Advanced%20Cloud%20Computing/immagine%203.png)
        
        The mount namespace (`mnt`) si different from of almost all the other namespaces. Indeed it has in it all the user informations and everything it needs to munt a device.
        
- <u>**UTS**</u>
    
    The UTS (UNIX Time-Sharing) namespace isolates two key system identifiers: the hostname and the domain name. This allows containers to present a unique identity to the network while sharing the same underlying hardware with other containers or the host system. For example, while the host system may have a hostname of `host1`, a container running within it can be configured to appear as `container1`. This capability is particularly useful in multi-tenant environments where each container must appear as an independent entity.
    
- <u>**IPC**</u>
    
    Inter-Process Communication (IPC) is essential for enabling processes to exchange data and signals. The IPC namespace isolates communication resources, such as POSIX message queues, semaphores, and shared memory segments. By creating an IPC namespace, processes within it can safely communicate without interfering with processes outside the namespace. This is particularly valuable in containerized environments, where processes in different containers must remain isolated to ensure security and reliability.
    
- <u>**TIME**</u>
    
    The TIME namespace provides an abstraction for time management. It allows processes to define their own view of time, including system clocks and timestamps. This feature is essential for applications that require customized time configurations. For instance, a container might need to simulate a different timezone or experiment with time-sensitive processes without affecting the host system or other containers. By isolating time settings, the TIME namespace ensures consistent and predictable behavior within the container.
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%204.png)
    
- <u>**MNT**</u>
    
    The mount namespace isolates the filesystem mount points of a process, allowing containers to have their own view of the filesystem hierarchy. This means that a container can mount or unmount filesystems independently of the host or other containers. For example, the `/proc` directory, which provides access to kernel data structures, can be mounted separately within a container, ensuring that the container only sees its own processes and system information.
    
    The mount namespace is particularly critical for containers because it enables each container to have a customized filesystem layout. This isolation ensures that changes made to the filesystem within one container do not affect others, maintaining a secure and independent environment for each containerized application.
    
- <u>**CGROUP**</u>
    
    The cgroup (control group) namespace isolates and manages system resources, such as CPU, memory, and disk I/O, for processes within a container. It ensures that processes in one container cannot monopolize system resources, thereby preventing resource starvation for other containers or the host system. Additionally, the cgroup namespace enables live migration of containers by allowing resource limits and configurations to move seamlessly with the container.
    
    For example, a cgroup can be configured to limit the memory usage of a container to 1 GB. If a process within the container attempts to exceed this limit, the cgroup will intervene, ensuring that the process adheres to the predefined resource constraints. This level of control is essential for maintaining system stability and ensuring fair resource allocation in multi-tenant environments.
    
    ---
    
    Add a cgroup filesystem when live migrating containers, and for security.
    
    (useful for example if we want a process in the container to automatically manage memory of its childrens and so on)
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%205.png)
    

## Network Namespaces

### Network interfaces

![The pink ones are the one we aare interersted in!](Advanced%20Cloud%20Computing/immagine%206.png)

The pink ones are the one we aare interersted in!

- `bridge`
    
    establish a connection between different VMs or containers
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%207.png)
    
    - TAP:
        
        ![immagine.png](Advanced%20Cloud%20Computing/immagine%208.png)
        
        used to connect VM
        
    - TUN:
        
        ![immagine.png](Advanced%20Cloud%20Computing/immagine%209.png)
        
        used by applications (e.g. VPN)
        
- `ipip`
    
    establishs a point to point communication
    
- `ipoib`
    
    same of ipip but for infiniband
    
- `veth`
    
    Virtual ethernet, most commonly used.
    
    It’s a layer 3 connection
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2010.png)
    
    used to connect containers
    
- `macvlan`
    
    Futuristic view for containers comunication.
    
    CNI (container network interspace)
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2011.png)
    
- `vlan`/`vxlan`
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2012.png)
    
    each container has a different VLAN ID specified in 820.1Q
    
    - Dest MAC: pod of the container to reach
    - Source MAC: pod of the mittent container
    - Outer dest MAC is the MAC address of the machine where the container to reach is
    - Outer source MAC is the MAC address of the machine where the source container is
    
    ![VXLAN: cube CNI very realistic implementation](Advanced%20Cloud%20Computing/immagine%2013.png)
    
    VXLAN: cube CNI very realistic implementation
    

### THE ip addr COMMAND

```r
1: lo: <loopback>
   mtu 65536 qdisc noop state DOWN group default qlen 1000
   link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

allow internal communication with local services that can be hosted for diagnostics, troubleshooting

eg: name resolution (DNS)

```r
2: ptp-veth-one@ptp-veth-two: <broadcast,multicast,m-down>
   mtu 1500 qdisc noop state DOWN group default qlen 1000
   link/ether f6:95:31:21:19:ea brd ff:ff:ff:ff:ff:ff</broadcast,multicast,m-down>
```

- <u>**number**</u>: represents the unique interface id.
- <u>**one@two**</u>: is the interface name before the @ and where it goes
- <u>**BROADCAST,MULTICAST**</u>: This interface supports broad and multicasting
- <u>**mtu 1500**</u>: The maximum transfer unit this interface supports
- <u>**qdisc noop**</u>: The scheduler is using a discipline called, none.
- <u>**state DOWN**</u>: The interface is not connected. To bring it up we must issue the ip link set dev `interface_name` up command on both sides of the cable.
- <u>**group default**</u>: This interface is in the "default" interface group.
- <u>**qlen 1000**</u>: The maximum length of the transmission queue.
- <u>**link/ether**</u>: The MAC address of the interface, and broadcast

### Interface and namespace

- <u>**Network NS**</u>
    
    Isolation of the systemnetworking resources:
    
    - network devices,
    - IPv4 and IPv6 protocol stacks,
    - port numbers (sockets),
    - IP routing tables,
    - firewall rules,
    - the /proc/net ,/sys/class/net directories
- <u>**RUN FS**</u>
    
    run directory is designed to allow applications to store the data they require. Files in this directory include process IDs, socket information, lock files, and other data that is required at runtime.
    
    run is needed for ip to work and have the necessary privileges to create the files corresponding to the network namespaces we are creating.
    
- <u>**Example: create and connect two ns**</u>
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2014.png)
    
    ```bash
    #let's create a new set of namespaces (~container)
    unshare -UrmpunT -f /usr/bin/bash
    # we need to mount run and proc namespaces
    mount -t tmpfs tmpsf /run/ #
    muunt -t proc proc /proc
    # -------------------- check --------------------
    lsns # lists all active namespaces 
    ```
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2015.png)
    
    We will work only on net namespaces, they are so important that ip command can handle them, let’s create all 
    
    ```bash
    # -------------------- check --------------------
    lsns -t net # lists all "net" type namespaces
    ```
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2016.png)
    
    Let’s create the two namespaces we are going to connect
    
    ```bash
    ip netns add ns1 # add ns1 to ip namespace
    ip netns add ns2 # add ns2 to ip namespace
    # -------------------- check --------------------
    # lists all "net" type namespaces
    lsns -t net # or 'ip netns list'
    # we should see ns1 and ns2 now
    ```
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2017.png)
    
    Now tat we have the newspaces, let’s check their content from a network prospective.
    
    ```bash
    # -------------------- check --------------------
    ip a # lists all net interfaces
    # we should not see ns1 and ns2 in our main ns
    ip nets exec ns1 ip a
    # nothing in ns1
    ip nets exec ns1 ip a
    # and in ns2
    ```
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2018.png)
    
    Let’s create the veth interfaces
    
    ```bash
    ip link add ptp-in1 type veth peer name ptp-in2
    # -------------------- check --------------------
    ip a # let's list again our net ns
    # now we should see the two veth interfaces
    ip -d link show type veth # shows veth interfaces
    ```
    
    ![<u>**Look**</u>: @ notation state the L1 connection](Advanced%20Cloud%20Computing/immagine%2019.png)
    
    <u>**Look**</u>: @ notation state the L1 connection
    
    Now we can move those interfaces between namespaces
    
    ```bash
    ip link set ptp-in1 netns ns1
    ip link set ptp-in2 netns ns2
    # -------------------- check --------------------
    ip --all netns exec ip a # exec 'ip a' in all netns
    # now our ns should have their interface
    ```
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2020.png)
    
    Now we need to add them an IP and activate the interface
    
    ```bash
    ip netns exec ns1 ip addr add 10.10.10.10 dev ptp-in1
    ip netns exec ns2 ip addr add 10.10.10.20 dev ptp-in2
    # -------------------- check --------------------
    ip --all netns exec ip a # exec 'ip a' in all netns
    # now our ns should have their ip address and an acrivated interface
    ```
    
    ![immagine.png](Advanced%20Cloud%20Computing/6fd0b3f4-9207-4238-811a-bb9848f24cbe.png)
    
    ```bash
    ip netns ns1 ip link set dev ptp-in1 up
    ip netns ns2 ip link set dev ptp-in2 up
    # Finally our connection should be UP!
    # -------------------- check --------------------
    ip --all netns exec ip a
    ```
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2021.png)
    
    Connection is up, but routes are missing 
    
    ```bash
    # shows ping between ns1 and ns2
    ip netns exec ns1 ping 10.10.10.20
    # It should throw error
    # -------------------- check --------------------
    ip netns exec ns1 ip r
    # we should not see output (routers are missing)
    ```
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2022.png)
    
    ```bash
    ip netns ns1 ip addr add 10.10.10.10/24 dev ptp-in1
    ip netns ns2 ip addr add 10.10.10.20/24 dev ptp-in2
    # -------------------- check --------------------
    ip netns exec ns1 ip r
    # we should see a route now
    ip netns exec ns1 ping 10.10.10.20
    ```
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2023.png)
    
    Now connection is up and running!
    
    Let’s simulate a service:
    
    - NS1: server
    
    - NS2: client
    
    ```bash
    ip netns exec ns1 python3 -m http.server 80
    # service startes
    # -------------------- check --------------------
    lsns -t net # check net ns
    ```
    
    ![Note: `Ctrl+z`  (^Z) stops the execution of a program, then `bg` continues its execution in background.](Advanced%20Cloud%20Computing/immagine%2024.png)
    
    Note: `Ctrl+z`  (^Z) stops the execution of a program, then `bg` continues its execution in background.
    
    ```bash
    # -------------------- check --------------------
    # 'curl' makes an HTTP request to the server
    ip netns exec ns2 curl 10.10.10.10
    ```
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2025.png)
    

### Container engine: PODMAN

Podman is a powerful, open-source container engine designed for managing containerized applications. It is particularly suited for single-node container projects and provides a straightforward alternative to Docker with some distinct advantages.

- <u>**Key Features and Capabilities**</u>
    - <u>**Key Features**</u>
        1. **Single-Node Container Projects**
            
            Podman is optimized for running containers on a single machine. It is a lightweight solution for local development, testing, and deployment of containerized applications without the overhead of a full container orchestration system like Kubernetes.
            
        2. **Developing, Building, and Running Containers**
            
            Podman supports the complete lifecycle of containerized applications. Developers can:
            
            - Build container images using containerfiles (similar to Dockerfiles).
            - Run and manage containers interactively or in detached mode.
            - Manage container storage and logs efficiently.
        3. **Familiar and Simple Command-Line Interface**
            
            Podman provides a CLI that is nearly identical to Docker's. For example, commands like `podman run`, `podman ps`, and `podman build` work just as their Docker equivalents. This makes transitioning from Docker to Podman seamless for developers.
            
        4. **Systemd Integration**
            
            Podman integrates cleanly with `systemd`, enabling containers to be managed as system services. This is particularly useful for:
            
            - Automatically starting containers at boot time.
            - Managing container lifecycles alongside other system services.
            - Simplifying the deployment of persistent containerized applications on Linux systems.
        5. **Rootless Mode**
            
            One of Podman's standout features is its **rootless mode**, which works out-of-the-box. In this mode:
            
            - Containers can be run by non-root users, reducing the security risks associated with running container engines with elevated privileges.
            - Rootless mode ensures that containers are isolated from the system, providing an additional layer of security.
            - Podman does not rely on a centralized daemon like Docker, allowing for more secure and user-friendly container management.
    - <u>**Configurations files for containers**</u>
        
        Container engines rely on configuration files to define system-wide or user-specific settings. These files store configurations for container runtimes, networking, storage, and other container-related functionalities.
        
        - **System-wide Configurations**: `/etc/containers`
            
            This directory contains configuration files that apply globally to all users on the system. Examples include policies for image signatures, default storage drivers, and runtime settings.
            
        - **User-specific Configurations**: `~/.config/containers`
            
            This directory allows individual users to override global settings with personal configurations, ensuring flexibility and customization for development or testing environments.
            
    - <u>**Container Engine: CRI-O**</u>
        
        CRI-O is a lightweight container runtime designed specifically for Kubernetes environments. Its primary purpose is to serve as a Kubernetes Container Runtime Interface (CRI) implementation. Here are some key characteristics of CRI-O:
        
        1. **Optimized for Kubernetes**
            
            CRI-O is built to integrate seamlessly with Kubernetes clusters, focusing on efficient and reliable container runtime functionality. However, it has limited use outside Kubernetes environments due to its narrow focus.
            
        2. **Limited Docker Compatibility**
            
            While CRI-O can pull and run Docker-compatible images, its feature set does not fully align with Docker or Podman, making it less versatile for standalone use cases.
            
        3. **Interaction via `crictl`**
            
            Instead of using Docker-like commands, CRI-O uses `crictl` for managing containers. This tool is specifically designed for Kubernetes-centric workflows, including managing pods, containers, and images.
            
        4. **Configuration Files**
            - `/etc/crio`: Stores runtime-specific configurations for CRI-O.
            - `/etc/cni`: Used for networking configurations, supporting a wide range of plugins like Flannel, Calico, or Weave.
    - <u>**Podman commands**</u>
        
        Podman provides a rich set of commands to manage containers and images efficiently.
        
        Below is a reference table of commonly used commands:
        
        | <u>**Command**</u> | <u>**Action**</u> |
        | --- | --- |
        | `podman ps (—all)`  | List rrunning containers (and stopped) |
        | `podman run (-it -rm)` | runs a container (interactive mode, remove at the end) |
        | `podman stop <name/id>` | stop a running container |
        | `podman start <name/id>` | starts a stopped container |
        | `podman rm <name/id>` | remove a stopped container (possible data loss) |
        | `podman images` | lists available container images |
        | `podman image rm <image>` | remove an image |
        | `podman exec <name/id> <command>` | execute a command in a pod |
        | `podman kube <command> <pod_name>` | allow to interact with kubernates |
        
- <u>**Volumes in Podman**</u>
    
    Volumes in Podman provide a mechanism to persist and share data between the host and containers, or among containers themselves. They are essential for scenarios where containers need to retain data beyond their lifecycle or communicate with each other.
    
    - <u>**Host volumes**</u>
        
        Host volumes allow directories from the host to be mounted into containers. This is achieved using the `--volume` option when running a container:
        
        ```bash
        podman run —volume HOST-DIR:CONTAINER-DIR <image>
        ```
        
        **SELinux Options (`z` and `Z`)**
        
        When using SELinux, volume labeling is critical to ensure proper permissions:
        
        - **`z`**: Labels the volume content as **shared** among multiple containers. Use this option when multiple containers need to access the same volume.
        - **`Z`**: Labels the volume content as **private** and unshared, ensuring no other container can access it.
        - <u>**Example: mount a Host Directory**</u>
            
            ```bash
            podman run --volume /host/data:/container/data:Z -it ubuntu bash
            ```
            
            This mounts `/host/data` from the host system into `/container/data` in the container, with private access.
            
    - <u>**Named volumes**</u>
        
        Named volumes are managed entirely by Podman, abstracting the underlying host directory. They are useful for decoupling container data from specific host paths.
        
        - **Creating a named volume**
            
            ```bash
            $ podman volume create webdata
            ```
            
        - **Using a Named Volume**
            
            ```bash
            podman run --volume webdata:/data -it ubuntu bash
            ```
            
        - **Inspecting Named Volumes**
            
            To find where Podman stores the data for named volumes:
            
            ```bash
            $ podman volume inspect --all | jq ".[].Mountpoint"
            ```
            
            This command shows the host directories used by Podman to store volume data.
            
    - <u>**Empty dir**</u>
        
        `EmptyDir` volumes are temporary storage volumes tied to the lifecycle of a **Pod**. These volumes:
        
        - Are initially empty when the Pod starts.
        - Persist data across container crashes within the Pod.
        - Are deleted when the Pod is terminated or rescheduled to another node.
        
        **Features of EmptyDir**
        
        - <u>**Node-Local Storage**</u>
            
            Since `EmptyDir` is node-specific, the data is lost if the Pod is rescheduled to another node.
            
        - <u>**Performance**</u>
            - The performance of `EmptyDir` depends on the storage medium (e.g., disk or memory).
            - Using the `medium: Memory` configuration can enable high-performance storage.
    - <u>**Use Cases for Volumes**</u>
        1. **Host Volumes**
            - Persist application data across container restarts.
            - Share configuration files or logs between the host and containers.
            - Bind multiple containers to the same directory for shared data access.
        2. **EmptyDir**
            - **Temporary Data Storage**: Ideal for scratch space or caching data during runtime.
            - **Inter-Container Communication**: Containers in the same Pod can read/write shared files.
            - **High-Performance Use Cases**: If configured with `medium: Memory`, it can provide a fast in-memory storage solution.
        3. **Named Volumes**
            - Suitable for decoupling storage from specific host paths.
            - Ensures data portability between different environments (e.g., development, testing, production).
        
        <u>**Applications of Volumes**</u>
        
        1. **Data Processing Pipelines**
            
            Volumes facilitate intermediate storage for batch processing or streaming data workflows.
            
        2. **Web Applications**
            
            Store configuration files, uploaded assets, and application logs.
            
        3. **Machine Learning**
            
            Provide temporary or persistent storage for datasets, model checkpoints, or training logs.
            
        4. **Database Systems**
            
            Retain database files to ensure persistence across container restarts.
            

### **Container Device Interface (CDI)**

The **Container Device Interface (CDI)** is a specification designed to enable container runtimes to support third-party devices (e.g., GPUs) as abstract resources. It provides a structured way to define and expose devices to containers, making containers "device-aware" without managing the underlying resources.

- <u>**Key Concepts**</u>
    1. **Device as an Abstract Resource**
        
        CDI treats devices as resources, identified by a **Fully Qualified Name (FQN)**. This ensures precise referencing and avoids conflicts.
        
        Example:
        
        ```
        vendor.com/class=unique_name
        
        ```
        
    2. **Scope of CDI**
        
        CDI focuses on enabling containers to interact with devices, without taking responsibility for resource management. It simplifies device access by standardizing how devices are exposed to containers.
        
    
    The naive approach to passing a device to a container involves exposing a **device node**. However, managing devices in practice requires more than this, such as:
    
    - **Exposing Multiple Device Nodes**: Some devices require multiple nodes to function properly.
    - **Mounting Runtime-Specific Files**: Files from the runtime namespace may need to be mounted.
    - **Hiding Entries in `/proc`**: To isolate devices, certain entries in `procfs` might need to be hidden.
    - **Compatibility Checks**: Ensures the container can run on the specified device (e.g., version mismatches).
    - **Runtime-Specific Operations**: Tailored actions for different runtime environments (e.g., VM-based vs. Linux container runtimes).
    - **Device-Specific Operations**: Tasks like scrubbing GPU memory or initializing special device features.
    
    CDI addresses these complexities by providing a standard interface for defining and managing devices.
    
- <u>**How Does CDI Work?**</u>
    1. **Configuration Files**
        
        CDI uses JSON or YAML configuration files stored in:
        
        - `/etc/cdi`: Persistent system-wide configurations.
        - `/var/run/cdi`: Temporary runtime-specific configurations.
        
        These files define the devices and their properties. For instance, a tool like `nvidia-ctk` can generate a configuration file for NVIDIA GPUs:
        
        ```bash
        nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
        
        ```
        
    2. **Using Fully Qualified Names (FQNs)**
        
        The device FQNs are passed to the runtime via container engine options. For example:
        
        ```bash
        podman run --device vendor.com/device=all <image>
        
        ```
        
    3. **Automation Tools**
        
        Tools like `nvidia-ctk` or other vendor-specific utilities simplify populating CDI configuration files.
        
- <u>**Example: Running a Large Language Model (LLM) with CDI**</u>
    
    The following example runs an LLM container using Podman, exposing NVIDIA GPUs as CDI devices:
    
    ```bash
    podman run --device nvidia.com/gpu=all \
      -v ~/AI/ollama:/root/.ollama \
      -p 11434:11434 \
      --security-opt=label=disable \
      --name ollama ollama/ollama
    
    ```
    
    - **Explanation**:
        - `-device nvidia.com/gpu=all`: Exposes all GPUs using the NVIDIA CDI configuration.
        - `v ~/AI/ollama:/root/.ollama`: Mounts the `~/AI/ollama` directory for persistent data.
        - `p 11434:11434`: Maps port `11434` for accessing the container.
        - `-security-opt=label=disable`: Disables SELinux labeling for compatibility.
    1. **Using the LLM**
    After the container is running, you can execute commands interactively:
    
    This executes the `gemma:7b` model within the container.
        
        ```bash
        podman exec -it ollama ollama run gemma:7b
        ```
        
        ![immagine.png](Advanced%20Cloud%20Computing/immagine%2026.png)
        

## Kubernetes

### **Deployment in a realistic environment**

- <u>**QEMU/KVM**</u>
    
    This following diagram provides a detailed view of the architecture of a virtual machine (VM) running on KVM (Kernel-based Virtual Machine) within a Linux environment. It illustrates the interaction between various components, starting from the VM's internal operations to the underlying physical hardware.
    
    ![immagine.png](Advanced%20Cloud%20Computing/immagine%2027.png)
    
    1. <u>**KVM Guest (Virtual Machine)**</u>
        
        The KVM guest represents the virtual machine running on top of KVM. It includes the following components:
        
        - **Applications**: The processes and programs running inside the VM. From the perspective of these applications, the VM behaves as a standard physical server.
        - **Guest Kernel (File System, Block Devices, Drivers)**: The guest operating system kernel manages the file system, block devices (e.g., virtual disks), network interfaces, and more. While it perceives direct hardware access, all operations are virtualized by the host.
        - **Virtual CPUs (vCPUs)**: Instead of physical CPUs, the VM operates on virtual CPUs. Each vCPU corresponds to a thread managed by KVM and QEMU on the host system. These threads execute the guest’s instructions as if they were physical CPUs.
    2. <u>**QEMU (Hardware Emulation)**</u>
        
        QEMU operates outside the VM, in the user space of the host system. Its key roles include:
        
        - **Hardware Emulation**: QEMU emulates hardware components not natively supported by KVM, such as virtual I/O devices, network cards, disk controllers, and virtual BIOS/UEFI.
        - **I/O Thread Management (iothread)**: QEMU uses dedicated threads to handle I/O operations on behalf of the guest, forwarding requests to the host system for processing (e.g., disk or network operations). These threads ensure asynchronous handling of I/O events without blocking the virtual CPUs.
            
            > Note: Only one thread at a time can execute QEMU code due to the `qemu_mutex`, ensuring safe and consistent operations.
            > 
    3. <u>**KVM (kvm.ko Kernel Module)**</u>
        
        KVM is a Linux kernel module (`kvm.ko`) that enables efficient virtualization by leveraging hardware extensions such as Intel VT-x or AMD-V. KVM performs the following:
        
        - **Host-Guest Switching**: KVM allows seamless context switching between the host and the guest execution.
        - **Intercepting Privileged Instructions**: When the guest attempts privileged operations (e.g., accessing virtual devices), KVM intercepts these via a `vmexit` event and delegates the task to QEMU for software emulation.
    4. <u>**Linux Kernel (Host)**</u>
        
        The Linux kernel on the host manages the physical hardware resources, including CPU, memory, storage, and networking. When QEMU requests I/O operations on behalf of the guest, these are handled by the host kernel and directed to the physical devices.
        
    5. <u>**Physical Hardware**</u>
        
        At the lowest level, the architecture relies on physical hardware, including:
        
        - **CPUs**: Physical processors (e.g., `cpu0`, `cpuN`) on the host machine execute the virtual CPUs via KVM.
        - **Storage Devices**: Physical disks provide the underlying storage for the virtual disks seen by the guest.
        - **Other Hardware Components**: Network interfaces, memory, and peripheral devices are shared between the host and its virtualized guests.
- <u>**Realistic Deployment Scenarios**</u>
    
    This architecture is highly relevant for Kubernetes in realistic environments where KVM is used as the virtualization platform for Kubernetes nodes:
    
    1. **Virtual Nodes**: Multiple VMs can be created using KVM, each acting as a Kubernetes node (running components like `kubelet` and `kube-proxy`).
    2. **Resource Abstraction**: Kubernetes perceives each VM as a physical node. The vCPUs in the VM act as computational resources, while virtual disks can be mapped to persistent volumes managed by Kubernetes.
    3. **Isolation Layers**: KVM provides VM-level isolation, while Kubernetes adds container-level orchestration and management.
    4. **I/O and Networking**: Virtual networking interfaces and block devices are passed from the host to the VM, then further abstracted by Kubernetes for pod networking (using Calico, Flannel, or similar tools) and storage.
    
    <u>**How It All Fits Together**</u>
    
    In a production environment, this stack ensures flexibility, portability, and robust isolation across multiple levels:
    
    - **Applications in Containers**: Run inside Kubernetes-managed pods.
    - **Containers in VMs**: Provide an additional layer of isolation and resource control.
    - **VMs on KVM**: Offer hardware abstraction and efficient use of host resources.
    
    Understanding this layered model helps to appreciate the complexities of modern cloud infrastructure and its reliance on virtualization to deliver scalable, isolated, and efficient computing environments.
    

### VIRSH

**Virsh** is a command-line interface designed to manage virtual machines (VMs) on a host system. By interacting with the **libvirt** library, virsh provides an abstraction layer that supports various virtualization technologies such as KVM, QEMU, Xen, and more. System administrators and developers commonly use virsh to start, stop, configure, and monitor VMs without needing a graphical interface. For example, commands like `virsh list --all` or `virsh start <vm>` allow users to seamlessly handle their virtual environments through the terminal.

While virsh is a powerful and scriptable tool, it is not the only method available. There are other tools and platforms that work alongside or on top of libvirt, each catering to different needs and preferences.

![immagine.png](Advanced%20Cloud%20Computing/immagine%2028.png)

<u>**Additional Virtualization Management Tools and Platforms**</u>

**virt-manager** offers a graphical user interface (GUI) for managing virtual machines through the libvirt API. Unlike virsh’s command-line environment, virt-manager provides an intuitive visual approach. It allows administrators to view consoles, adjust CPU and memory allocations, manage storage devices, and configure networking. Its user-friendly interface appeals to those who prefer not to rely on the command line or who want to quickly grasp the state of their virtual infrastructure.

For more complex and large-scale scenarios, platforms like **OpenStack** come into play. OpenStack is a comprehensive cloud computing framework that orchestrates large IaaS (Infrastructure as a Service) deployments. It integrates multiple services—such as Nova for compute, Neutron for networking, and Cinder for storage—allowing organizations to build and manage entire data center infrastructures. Using OpenStack, businesses can quickly provision, manage, and scale numerous VMs and services through well-defined APIs and automated workflows.

Another option for enterprise-level virtualization management is **oVirt**, which is built on top of KVM and libvirt. Similar in purpose to VMware vSphere, oVirt provides a scalable solution for managing large sets of virtual machines. It supports features like live migration, high availability, and both CLI and GUI interfaces. As an open-source platform, oVirt is attractive to organizations seeking a flexible, vendor-neutral solution.

<u>**The libvirt Ecosystem and Virtualization Approaches**</u>

Central to many of these tools is **libvirt**, a unified API and management framework that abstracts the complexities of various virtualization platforms. By using libvirt, administrators and developers can write code or run commands that apply consistently across different hypervisors, without having to learn the details of each specific technology.

Within the libvirt ecosystem, you’ll encounter multiple virtualization technologies:

- **KVM (Kernel-based Virtual Machine)**: An integral part of the Linux kernel, KVM allows hardware-accelerated virtualization. With hardware extensions like Intel VT-x or AMD-V, KVM can efficiently run multiple VMs on the same host.
- **LXC (Linux Containers)**: Unlike full virtualization platforms, LXC provides lightweight containers that share the host’s kernel. This approach enables running multiple isolated Linux systems on a single host without the overhead of full virtualization.
- **OpenVZ**: Similar in concept to LXC, OpenVZ provides container-based virtualization. It is known for efficient resource utilization, though it has some architectural differences from LXC.
- **Xen**: A hypervisor that can run multiple operating systems in parallel on the same hardware. Widely adopted in cloud services, Xen supports both full and para-virtualization, offering flexibility and performance benefits.
- **ESX/ESXi**: VMware’s enterprise hypervisor solutions, widely used in data centers for robust virtualization, supporting advanced features and proprietary management tools.
- <u>**Example: Network configuration**</u>
    
    The XML example below demonstrates how to set up a virtual network using libvirt. In this configuration, a network named **`kub-devel`** is defined in NAT mode, with a DHCP range that ensures each VM receives an IP address dynamically. This approach is particularly useful when you need a private, controlled environment where VMs can access external resources without exposing them directly to the internet.
    
    ```xml
    <network>
      <name>kub-devel</name>
      <forward mode="nat">
        <nat>
          <port start="1024" end="65535">
          </port>
        </nat>
      </forward>
      <ip address="192.168.133.1" netmask="255.255.255.0">
        <dhcp>
          <range start="192.168.133.2" end="192.168.133.29">
          </range>
        </dhcp>
      </ip>
    </network>
    ```
    
    In this snippet, the `<name>` element sets the network name, `<forward mode="nat">` ensures outbound connectivity with NAT translation, and `<dhcp>` defines the IP range for automatic assignment to VMs. This setup isolates guest systems behind the host’s IP, offering a secure and manageable environment.
    

### **Vagrant**

While the tools seen previously focus on the virtualization layer itself, **Vagrant** addresses another area: simplifying the creation and maintenance of development environments. Vagrant uses configuration files to define consistent setups that can be easily shared among team members. By supporting multiple providers, including VirtualBox, VMware, and libvirt, Vagrant allows developers to spin up ready-to-use virtual machines with a single command. In many ways, Vagrant does for virtual machines what Docker does for containers—makes them reproducible, portable, and easy to manage.

<u>**Vagrantfile**</u>

Vagrant environments are specified in a file named **`Vagrantfile`**, which uses a Ruby-based configuration syntax to describe all aspects of your VM: the base image, CPU and memory allocations, networking configurations, and provisioning scripts.

- <u>**Example**</u>
    
    Below is an example that defines a set of servers using Fedora 41 as the base image, attaches them to the `kub-devel` virtual network defined earlier, and runs a shell provisioning script for each host. Memory, CPU count, and other provider-specific settings (like `qemu_use_session`) are also specified here, ensuring that every developer who runs `vagrant up` gets the exact same environment.
    
    ```ruby
    servers = [
      { :hostname => "k01", :ip => "192.168.133.80" },
      # { :hostname => "k02", :ip => "192.168.133.81" },
    ]
    
    Vagrant.configure("2") do |config|
      config.vm.box = "fedora/41-cloud-base" # Define the base image
      config.vm.provider :libvirt do |lv|
        lv.qemu_use_session = false          # Avoid unnecessary session configurations
        lv.memory = 2048                    # Allocate 2GB of memory
        lv.cpus = 2                         # Allocate 2 CPU cores
      end
    
      servers.each do |conf|
        config.vm.define conf[:hostname] do |node|
          node.vm.hostname = conf[:hostname]                # Set the hostname
          node.vm.synced_folder ".", "/vagrant", disabled: true # Disable folder syncing
          node.vm.network :private_network,
                          libvirt_network_name: 'kub-devel' # Attach to 'kub-devel' network
          node.vm.provision :shell,
                            path: './bash_provisioning.sh', # Provision using a shell script
                            args: [conf[:ip]]              # Pass the VM's IP as an argument
        end
      end
    end
    
    ```
    
    In this configuration, `config.vm.box` selects the base image, `config.vm.provider` sets parameters for the chosen provider (libvirt in this case), `node.vm.network` attaches the VM to the previously defined network, and `node.vm.provision` triggers the provisioning script. By keeping these definitions in a single file, Vagrant ensures that every environment deployed from it is consistent and easily replicable.
    

### System setup

```bash
# Load modules
modprobe overlay
modprobe br_netfilter # enables netfilter to run on top of bridges

# make load permanent
cat << EOF | tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

# change kernel parameters
cat << EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net ipv4 ip forward = 1
EOF

# Load kernel parameters at runtime
systemctl --system

# disable zram
touch /etc/systemd/zram-generator.config
swapoff -a

# Security? What security? Disable SElinux
setenforce 0
sed - i 's/^SELINUX=enforcing$/SELINUX=permessive' /etc/selinux/config
```

installation

```bash
# attention to exclude
cat << EOF | tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.31/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.31/rpm/repodata/re
EOF
```

kubernetes installation

```bash
# utils
dnf install iproute-tc wget vim bash-completion bat -y
# CRI-o
dnf install crio -y
# real kube
dnf install -y kubelet kubeadm kubectl
```

![immagine.png](Advanced%20Cloud%20Computing/immagine%2029.png)

```bash
sed -i 's/10.85.0.0\/16/10.17.0.0\/16/' /etc/cni/net.d/100-cri
systemctl enable --now crio
systemctl enable --now kubelet
kubeadm init --pod-network-cidr=10.17.0.0/16
# --services-cidr=10.96.0.0/12 /default
# --control-plane-endpoint 192.168.132.80 /needed for HA
```

<aside>
<img src="https://app.notion.com/icons/view_blue.svg" alt="https://app.notion.com/icons/view_blue.svg" width="40px" />

<u>**Minikube**</u>

Minikube creates a single node, useful for learning

- cluster running on your local machine
- Provides a hands-on environment for learning
- Ideal for DevOps
</aside>

### Kubernetes clients

- kubectl alias k=kubectl, official tools: kubectx, kubens
- k9s, cli, non official, way better
- OpenLens, nice if you don't like CLI tools

best practice: remote control you cluster from your PC

…

### Replica Sets

multiple replicas of a container running at a particular time reasons:

- Redundancy
- Failure toleration
- Scale (Higher request-processing capacity)
- Sharding (different parts of a computation in parallel)

ReplicaSet combines a cookie cutter and a desired number of cookies into a single object.

<u>**Pod and ReplicaSets**</u>

ReplicaSets create and manage Pods: they do not own the Pods

ReplicaSets use label queries to identify the set of Pods they should be managing.

<aside>
<img src="https://app.notion.com/icons/view_blue.svg" alt="https://app.notion.com/icons/view_blue.svg" width="40px" />

Deleating a label form a pod will remove it from the ReplicaSet.

</aside>

- <u>**Example: a Replica Set**</u>
    
    ```bash
    apiVersion : apps/v1
    kind : ReplicaSet
    metadata :
     labels:
    	 app : nginx
    	 version : "1.25.0"
     name : nginx # must have!
    spec :
     replicas : 5
     selector :
    	 matchLabels :
    		 app : nginx
    		 version : "1.25.0"
     template : # tells the ReplicaSet how to create new pods
    	 metadata :
    		 labels :
    			 app : nginx         # these should match the
    			 version : "1.25.0"  # previous ones labels
    	 spec :
    		 containers:
    		 - name : "nginx"
    			 image : "nginx:1.25.0"
    ```
    

<u>**Typical operations**</u>

```bash
# describe the status
$ kubectl describe rs nginx
# recover pods by performing a filtering
$ kubectl get pods -l app=nginx,version="1.25.0"
# scale impratively
kubectl scale replicasets nginx --replicas=4
# delete
$ kubectl delete rs nginx {{ --cascade=false }}
# scale impratively
$ kubectl scale replicasets nginx --replicas=4
# recover pods by performing a filtering
$ kubectl get pods -l app=nginx,version="1.25.0"
# describe the status
$ kubectl describe rs nginx
```

<u>**Adding an autoscaler**</u>

![immagine.png](Advanced%20Cloud%20Computing/immagine%2030.png)

```bash
$ k get pods
**NAME         READY   STATUS    RESTARTS  AGE**
nginx-8bntd  1/1     Running   0         86s
nginx-hmczx  1/1     Running   0         86s
nginx-j2hsr  1/1     Running   0         86s
nginx-l5l2b  1/1     Running   0         86s
nginx-lsvsr  1/1     Running   0         86s

$ k autoscale rs nginx --min=1 --max=3 --cpu-percent=80
$ k get hpa
**NAME  REFERENCE         TARGETS       MIN  MAX  REP**
nginx ReplicaSet/nginx  cpu: 10%/80%  1    3    1

$ k get pods
**NAME         READY  STATUS   RESTARTS  AGE**
nginx-8bntd  1/1    Running  0         2m43s
```

<u>**Deployments**</u>

- Build on top of ReplicaSet
- manage the daily or weekly cadence of releasing new versions of your application (rollout)
- you will always interact only with Deployments.

<u>**Deploy a deployment**</u>

`k apply -f deployment.yaml`

```yaml
kind: Deployment
metadata:
	name: nginx
	namespace: default
spec:
	replicas: 5
	progressDeadlineSeconds: 600
	revisionHistoryLimit: 10
	strategy:
	rollingUpdate:
	# amount of extra pod
	maxSurge: 25%
	maxUnavailable: 25%
	type: RollingUpdate
```

<u>**Deployment strategy**</u>

- **Recreate Strategy [Downtime]**
    
    the immage in the ReplicaSet (create a new one) terminates all of the
    Pods associated with the old deployment.
    
- **RollingUpdate Strategy [No downtime]**
    
    out a new version of your service while it is still receiving user traffic.
    updating a few Pods at a time, moving incrementally until all of the
    Pods are running the new version of your software. Managing multiple
    versions of your service
    
    <aside>
    <img src="https://app.notion.com/icons/view_blue.svg" alt="https://app.notion.com/icons/view_blue.svg" width="40px" />
    
    to use No downtime strategy, <u>**the application should support no downtime**</u>: 100% back and forward compatibility
    
    </aside>
    

<u>**Typical operations**</u>

Apply a new file with different container version will
trigger a rollout

```bash
$ kubectl apply -f deployment.yaml
$ kubectl rollout status deployments nginx
$ kubectl rollout pause deployments nginx
$ kubectl rollout resume deployments nginx
$ kubectl rollout history deployment nginx
$ kubectl rollout undo deployments nginx --to-revision=XXX
kubectl get pods -l app=nginx,version="1.25.0"
# scale impratively
$ kubectl scale replicasets kuard --replicas=4
# delete
$ kubectl delete rs nginx {{ --cascade=false }}
```

<u>**Jobs**</u>

Run a command, either once or on a schedule

```yaml
apiVersion: batch/v1
kind: Job
metadata:
	name: sleep
spec:
	template:
		spec:
			containers:
			- name: sleep
				image: busybox
				command:
					- "/bin/sleep"
					- "30"
		restartPolicy: OnFailure
```

...or consume data in parallel…

<u>**Restart policies**</u>

- OnFailure (nonzero exit code)
- Never

<u>**Cron Jobs**</u>

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
	name: sleep
spec:
	# at 3 AM
	schedule: "0 3 * * *"
	jobTemplate:
		spec:
			template:
				spec:
					containers:
					- name: sleep
						image: busybox
						command:
							- "/bin/sleep"
							- "30"
				restartPolicy: OnFailure
```

<u>**Schedule notation**</u>

min hour day(month) month day (week)

Values:

- `*`: any value
- `,`: list separator
- `-`: range values
- `/`: step values

0 22 * * 1-5 At 22:00 on every day from Mon. through Fri.

### Stateful Sets

serve the scope of stateful application

- identifies each Pod with a number (with an hash function)
- hostname is sequential, contains pod number
- each Pod receives matching persistent storage.

When a Pod must be replaced, the new Pod is assigned the **same numeric** identifier and is attached to the **same storage**.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: sleep
spec:
  serviceName: sleep
  replicas: 2
  selector:
    matchLabels:
      app: sleep
  template:
    metadata:
      labels:
        app: sleep
    spec:
      containers:
        - name: sleep
          image: busybox
          command:
            - "/bin/sleep"
            - "3600"
          volumeMounts:
            - name: sleep-volume
              mountPath: /storagedir
					volumeClaimTemplates:
						- metadata:
							name: sleep-volume
						spec:
							storageClassName: longhorn
							accessModes:
							- ReadWriteOnce
							resources:
								request:
									storage: 10Mi
```

The persistem volume points to a folder and it’s where the data really is.

Persistem Volume Claim allows to specify storage amount (e.g. `10Mi`), how to access (e.g. `ReadWriteOnce`), the storage class.

PV → PVC → {}

The storage class defines 

Example

Storage Class 1 : HDD → filesystem (e.g. )

Storage Class 2 : SSD → filesystem

Storage Class 3 : SSD → distribuited filesystem (e.g. NFS)

Storage Class 4 : local persistem volume 

### Daemon Sets

- a specific number of Pods, each with a unique identity
- DaemonSet runs exactly one Pod per node,

control plane, add­on components for a cluster (network, storage, periferal discovery,..)

![immagine.png](Advanced%20Cloud%20Computing/immagine%2031.png)

SERVICES

Kubernetes Services provide a stable network endpoint to access a set of Pods. Decouple service consumers from Pods.

The goal is to enable load balancing, discovery, and scaling.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: metallb-webhook-service
  namespace: metallb-system
spec:
  type: ClusterIP # fake ip to address other pods
  clusterIP: 10.98.93.4
  ports:
    - port: 443
      protocol: TCP
      targetPort: 9443
  selector: # selects the pod wihch has the corresponding lables
    app.kubernetes.io/component: controller
    app.kubernetes.io/instance: metallb
    app.kubernetes.io/name: metallb
```

### Pod-to-Pod communication

<aside>
<img src="https://app.notion.com/icons/exclamation-mark-double_yellow.svg" alt="https://app.notion.com/icons/exclamation-mark-double_yellow.svg" width="40px" />

<u>**Kubernetes**</u>

*Kubernetes, also known as K8s, is an open source system for automating deployment, **scaling$^*$**, and management of containerized applications.* - *Kubernetes.io*

</aside>

*horizzontally and vertically

Scaling:

- vertically →
- horizontally → more devices communicating

![image.png](Advanced%20Cloud%20Computing/image.png)

CRI → container runtime interfaces

<u>**Container communication**</u>

In most cases, to work properly an application needs to communicate with other applications or services. We can distinguish 2 main cases:

- **Containers in the same pod**
    
    → *Trivial*: sharing the same network namespace, they can communicate using localhost
    
- **Containers in different pods**
    
    → That is a total different story
    

<aside>
<img src="https://app.notion.com/icons/exclamation-mark-double_yellow.svg" alt="https://app.notion.com/icons/exclamation-mark-double_yellow.svg" width="40px" />

<u>**Container Network Interface (CNI)**</u>

*A CNI plugin is responsible for inserting a network interface into the container network namespace (e.g., one end of a virtual ethernet (veth) pair) **and making any necessary changes on the host** (e.g., attaching the other end of the veth into a bridge).*

*It then assigns an IP address to the interface and sets up the routes consistent with the IP Address Management section by invoking the appropriate IP Address Management (IPAM) plugin.*

– *Kedar Vijay Kulkarni, RedHat*

</aside>

![image.png](Advanced%20Cloud%20Computing/image%201.png)

The way is to “convince” the pod to have access to a (*fake*) ethernet port.

- <u>**Calico: a BGP-based approach**</u>
    
    Uses BGP (Border Gateway Protocol) to delver pod-to-pod communication. It uses a daemonset to run its agent on each node with 3 main components:
    
    - <u>**felix**</u>→ Manages all the requiremetns for providing endpoints on the host nodes.
        - 
        - route programming.
        - ACM programming
    - <u>**bird</u>** → the BGP daemon; retries the routes from Felix and distributes them to the other hosts
    - <u>**confd</u>** → ensure the configuration is consistent and updated across the cluster
    
    ![image.png](Advanced%20Cloud%20Computing/image%202.png)
    
    <u>**Packet flow**</u>
    
    ![image.png](Advanced%20Cloud%20Computing/image%203.png)
    
    1. Pod A send a packet
    2. The net packet enters in node A root network namespace
    3. Felix configures the host’s routing table based on ip addresses
    4. Checks the needed network policies
        
        ![image.png](Advanced%20Cloud%20Computing/image%204.png)
        
    5. bird advertises Routes via BGP
    6. Packet is routed to node B
    7. Packet is ready to be sent to node B
        
        ![image.png](Advanced%20Cloud%20Computing/image%205.png)
        
    8. confd check → checks if all the informations are updated
    9. Packet reacher node B
    10. Packet delivered to pod B
- <u>**Flannel**</u>
    
    Uses a VXLAN (Virtual Extensible LAN) protocol to encapsulate the packets and route them across the nodes regardless of the underlying network infrastructure.
    It runs a binary agent flanneld on each node which is responsible for:
    
    ![image.png](Advanced%20Cloud%20Computing/image%206.png)
    
    - Subnet management
    - Encapsulation and Routing
    - IP Address Management (IPAM)
    - Configuration consistent and updated
    
    <u>**Packet flow**</u>
    
    ![image.png](Advanced%20Cloud%20Computing/image%207.png)
    
    1. Pod A generates a packet
    2. Packet forwarding to node A’s bridge
    3. Encapsulation
        
        ![image.png](Advanced%20Cloud%20Computing/image%208.png)
        
    4. Packet transmission over the physical network
    5. Decapsulation on node B
    6. Forwarding the packet to pod B
    7. Packet reception in pod B
- <u>**Cilium**</u>
    
    Uses eBPF (extended Berkeley Packet Filter) to executed JIT compiled programs in the kernel namespace.
    
    It works relying on the following pod**s**
    
    - **Cilium-operator** → resource monitoring, configuration management, . . .
    - **Cilium-agent** → manages the eBPF programs to handle the network traffic
    - <u>**Envoy**</u> → a sidecar proxy that can be used to provide additional features like load balancing, update with no downtime, . . .
    
    An operator is a set of instructions which semplifies and heads the deployment, the mantainence, 
    
    ![image.png](Advanced%20Cloud%20Computing/image%209.png)
    
    Packet flow
    
    ![image.png](Advanced%20Cloud%20Computing/image%2010.png)
    
    1. Pod A generates a packet
    2. Packet is forwarded to the node’s network stack
    3. Policy check
    4. Routing decision: if all tests pass the package continues, otherwise it get dropped.
        
        ![image.png](Advanced%20Cloud%20Computing/image%2011.png)
        
    5. Packet transmission
    6. Packet arrival at Node B
    7. 2nd policy check: if all tests pass the package continues, otherwise it get dropped.
    8. Packet delivery to pod B

How to compare CNI

- Spawn 2 pods in 2 (different) nodes
    
    ![image.png](Advanced%20Cloud%20Computing/image%2012.png)
    
- Each pod will have a container running
    
    ![image.png](Advanced%20Cloud%20Computing/image%2013.png)
    
- Perform ping-pong tests between the 2 pods.

MPI: Message Passing Interface: it contains a lots of functions to make container comunicate each other

---

<u>**well known ports**</u>

unencrypted port: 80 → fake is 8080

443 → fake is 8443

- **Web Servers**
    
    Web servers are critical for handling internet requests and delivering content like HTML pages, images, and videos. Two of the most popular web servers are **Apache HTTP Server** and **Nginx**, each with distinct strengths.
    
    - <u>**Apache HTTP Server**</u>
        
        Apache is a widely-used, open-source web server developed by the **Apache Software Foundation** in 1995. It is known for its flexibility and extensive support for various configurations.
        
        **Key Features**:
        
        1. **Modular Architecture**:
            
            Apache supports a wide range of modules, such as PHP, Python, and SSL, making it suitable for diverse hosting needs.
            
        2. **Rich Configuration Options**:
            - **Central Configuration**: Managed through `httpd.conf`, providing system-wide settings.
            - **Local Configuration**: `.htaccess` files allow directory-specific customizations, giving flexibility to developers.
        3. **Process-Based Model**:
            
            Apache creates a new process or thread for each request. While this ensures stability, it can become resource-intensive when handling many simultaneous connections.
            
        4. **Wide Compatibility**:
            
            Works seamlessly with most operating systems and programming languages, making it a solid choice for legacy applications and environments.
            
    - <u>**Nginx**</u>
        
        Nginx (pronounced "Engine-X") is a modern, high-performance web server launched in 2004, designed to address scalability issues present in older servers like Apache.
        
        **Key Features**:
        
        1. **Event-Driven Architecture**:
            
            Instead of creating a new process for each request, Nginx uses a non-blocking, asynchronous model. This allows it to handle thousands of simultaneous connections efficiently.
            
        2. **High Performance**:
            
            Nginx excels at serving static content (like HTML, images, and CSS) and includes built-in caching mechanisms for faster response times.
            
        3. **Reverse Proxy and Load Balancing**:
            
            It can act as a reverse proxy, distributing requests across backend servers, optimizing resource utilization, and ensuring high availability.
            
        4. **Centralized Configuration**:
            
            All settings are stored in a single configuration file, offering simplicity but requiring careful planning for complex setups.
            
    - **Key Differences and use cases**
        
        
        | **Feature** | **Apache** | **Nginx** |
        | --- | --- | --- |
        | **Architecture** | Process-based | Event-driven |
        | **Performance** | Stable for dynamic content | Exceptional for static content |
        | **Configuration** | Supports `.htaccess` for local adjustments | Centralized configuration only |
        | **Scalability** | Less efficient for high-concurrency traffic | Highly scalable |
        | **Best Use Cases** | Legacy applications, directory-level control | Static content, high-traffic environments |
        
        **When to Use Them**
        
        - **Use Apache** for applications that require fine-grained control at the directory level (e.g., `.htaccess`) or need compatibility with legacy environments.
        - **Use Nginx** when scalability and high performance are critical, such as for serving static content or acting as a reverse proxy in large-scale systems.
        
        By understanding their differences, you can select the right server for your specific needs or even combine them to leverage their strengths.