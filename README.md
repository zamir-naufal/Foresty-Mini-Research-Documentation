# Foresty-Mini-Research-Documentation

## Tools
1. 2 Virtual Machines (Linux Ubuntu), one acting as a server and one acting as a client
2. GNS3
3. Wireshark
4. conntrack
5. iptables

This research is done in an isolated lab.

## Topology Info

<img width="1679" height="935" alt="image" src="https://github.com/user-attachments/assets/7cac0f69-d7fe-49ec-892a-d5ad9076b416" />


## Experiment 1

The goal of my first experiment is to see what a normal TCP handshake looks like because I've never touched a firewall. So later I will know the difference between retransmission, packet loss, blocked, DROP, etc.

<img width="1610" height="894" alt="image" src="https://github.com/user-attachments/assets/a54b141c-56d4-4a41-bc43-aa79e47ef67e" />

Server IP is 192.168.56.10/24. Client is 192.168.56.20/24. Configured it in netplan .yaml.

Ruleset

iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

iptables -A INPUT -p tcp --dport 5201 -j ACCEPT

Commands

Server

Terminal 1

1. nc -l 5201 > /dev/null

Terminal 2

2. cd ~/lab
3. sudo timeout 40 tcpdump -i enp0s3 -s 96 -w exp1_baseline.pcap port 5201

Client:
1. while true; do echo "msg $(date +%T.%N)"; sleep 0.2; done | nc 192.168.56.10 5201

Result

208 packets, 0 dropped, 0 retransmissions. time: 21s

Minor hiccup, I didn't close my VMs and GNS3 properly, and it got corrupted also, no snapshots, so I restarted from the beginning, configured it again, and fyi experiment 1 was on Ubuntu 22. The new experiment will be run on Ubuntu 24.

## Experiment 1b

Same goal as before to see what a normal or healthy TCP handshake looks like before adding more rules into the firewall. 

<img width="1612" height="887" alt="image" src="https://github.com/user-attachments/assets/e12eff83-3a5f-4a6f-86c1-04520909869c" />

Result

171 packets, 0 dropped, 0 retransmissions. time: 20s

## Experiment 2

The goal of this experiment is to see what will happen when I add a DROP rule of client IP to the firewall and then start a new connection from the client to the server.

<img width="1611" height="890" alt="image" src="https://github.com/user-attachments/assets/a6982be7-040e-42a8-ad13-34ea3ef29223" />

As you can see from the image, the firewall dropped the new connection. The client continued sending a request/SYN since it wasn't answered by the server, it attempted to reconnect, assuming the packet was lost, hence the retransmission. Also, the time it takes to send a request again gets slower and slower. Since I only tested this for 60s, I don't know when the client eventually stops sending requests or whether it continues on.

Base Ruleset:

sudo iptables -F

sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

sudo iptables -A INPUT -p tcp --dport 5201 -j ACCEPT

sudo iptables -L INPUT -v -n --line-numbers

DROP Rule

sudo iptables -I INPUT 1 -s 192.168.56.20 -p tcp --dport 5201 -j DROP

sudo iptables -L INPUT -v -n --line-numbers

Commands

Server

cd ~/lab

sudo timeout 140 tcpdump -i enp0s3 -s 96 -w exp2_new_drop.pcap port 5201

Client

time nc -v 192.168.56.10 5201

Results

10 packets, 10 dropped, 9 retransmissions. time: 60s

## Experiment 3 

The goal of my next experiment is to see how a REJECT on a firewall looks and how it's different from experiment 2 DROP.

<img width="1615" height="888" alt="image" src="https://github.com/user-attachments/assets/d2d75288-07d1-4e8a-b1af-9b9ddb967fa2" />


Rule

iptables -I INPUT 1 -s 192.168.56.20 -p tcp --dport 5201 -j REJECT --reject-with tcp-reset

Commands
- Server: sudo timeout 60 tcpdump -i enp0s3 -s 96 -w exp3_new_reject_rst.pcap port 5201
- Client: time nc -v 192.168.56.10 5201 (2x)

Result

4 packets, 0 dropped, 2 rejected, 0 retransmissions

Notes

The new connection got rejected immediately by the firewall, and the client stopped sending requests. Different from experiment 2, where the client kept trying to establish a connection but the firewall was silently dropping it. Also, this experiment was done in 2 attempts, the first attempt .pcap was empty because the tcpdump timeout expired before nc ran, but the request did go through and can be seen in iptables.

## Experiment 4

Now the goal is to see what happened when an already established session gets a DROP rule from the bottom of the ruleset while it's still running.

<img width="1614" height="889" alt="image" src="https://github.com/user-attachments/assets/0a8bb320-ff9d-4451-85a5-10d732c23869" />

The drop starts after 15 seconds of running the active session. As soon as I add the rule, nothing changes the packets keep going through, and none are dropped. It could be because there is already a ruleset that established the client port to be allowed/establised on top of the DROP rule that was added from below.

Ruleset before the DROP
- sudo iptables -F
- sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
- sudo iptables -A INPUT -p tcp --dport 5201 -j ACCEPT

DROP rule added mid-session
- iptables -A INPUT -s 192.168.56.20 -j DROP 

Commands

Server 

Terminal 1

nc -l 5201 > /dev/null

Terminal 2

sudo timeout 90 tcpdump -i enp0s3 -s 96 -w exp4_est_append.pcap port 5201

Terminal 3 (DROP rule)

sudo iptables -A INPUT -s 192.168.56.20 -j DROP

sudo conntrack -L | grep 5201

Client

while true; do echo "msg $(date +%T.%N)"; sleep 0.2; done | nc 192.168.56.10 5201

Result

476 packets, 0 dropped, 0 rejected, 0 retransmissions, time: 41s

## Experiment 5 

Similar to experiment 4, but this time we add the drop rule from the top

<img width="1613" height="888" alt="image" src="https://github.com/user-attachments/assets/a37c16ff-5a3a-4692-b77b-ff90e6786bb0" />

As expected, since the DROP rule is inserted at the top of the iptables ruleset, it worked. The traffic after the DROP isn't answered by the server, hence retransmission. 

Ruleset before DROP
- sudo iptables -F
- sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
- sudo iptables -A INPUT -p tcp --dport 5201 -j ACCEPT

DROP rule added mid-session
- sudo iptables -I INPUT 1 -s 192.168.56.20 -j DROP

Commands 

Server

Terminal 1

nc -l 5201 > /dev/null

Terminal 2

cd ~/lab
sudo timeout 150 tcpdump -i enp0s3 -s 96 -w exp5_est_insert.pcap port 5201

Terminal 3

- date +%T.%N
- sudo iptables -I INPUT 1 -s 192.168.56.20 -j DROP
- sudo conntrack -L | grep 5201
- sudo iptables -L INPUT -v -n --line-numbers

Client

while true; do echo "msg $(date +%T.%N)"; sleep 0.2; done | nc 192.168.56.10 5201

Result

211 packets, 8 retransmissions, 0 rejected
