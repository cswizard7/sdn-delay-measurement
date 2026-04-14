# Network Delay Measurement Tool (Problem 15)

## Objective

To measure and analyze latency between hosts using Software Defined Networking (SDN) with Mininet and a Ryu controller.

---

## Tools Used

* Ubuntu 20.04 (Virtual Machine)
* Mininet
* Ryu Controller
* Open vSwitch
* Python

---

## Setup Instructions

### 1. Update System

sudo apt update
sudo apt upgrade -y

### 2. Install Mininet

sudo apt install mininet -y

### 3. Install Ryu Controller

sudo apt install python3-pip -y
pip3 install ryu

### 4. Fix Compatibility Issue

pip3 uninstall eventlet -y
pip3 install eventlet==0.30.2

---

## Execution Steps

### Step 1: Run Controller

python3 -m ryu.cmd.manager delay_controller.py

### Step 2: Run Mininet Topology

sudo mn --controller=remote --switch ovs,protocols=OpenFlow13 --topo single,3

---

## Results and Observations

### Screenshot 4: Default Topology Connectivity

![Screenshot 4](screenshots/screenshot4.png)
All hosts communicate successfully with 0% packet loss.

---

### Screenshot 6: Custom Topology Connectivity

![Screenshot 6](screenshots/screenshot6.png)
Three hosts connected to a single switch and communication is successful.

---

### Screenshot 8: Mininet with Controller

![Screenshot 8](screenshots/screenshot8.png)
Topology successfully connected to the remote SDN controller.

---

### Screenshot 9: RTT Measurement (h1 → h2)

![Screenshot 9](screenshots/screenshot9.png)
RTT values are recorded to measure latency between hosts.

---

### Screenshot 10: RTT Comparison (h1 → h3)

![Screenshot 10](screenshots/screenshot10.png)
Delay variation observed between different host paths.

---

### Screenshot 11: Controller Logs

![Screenshot 11](screenshots/screenshot11.png)
Controller detects ICMP packets using packet_in events.

---

### Screenshot 12: Flow Table

![Screenshot 12](screenshots/screenshot12.png)
Flow rules installed dynamically showing match-action behavior.

---

### Screenshot 13: Throughput Measurement (iperf)

![Screenshot 13](screenshots/screenshot13.png)
Network throughput measured between hosts.

---

## Performance Analysis

* Latency measured using ICMP ping (RTT values)
* Throughput measured using iperf
* Slight variation in delay observed across hosts
* High bandwidth observed due to virtual environment

---

## Conclusion

This project successfully demonstrates network delay measurement using SDN.
The controller dynamically installs flow rules, and latency is analyzed using RTT values.
The system effectively shows how SDN can be used for monitoring and analyzing network performance.
