# Foresty-Mini-Research-Documentation

## Tool's
1. 2 Virtual Machines (Linux Ubuntu), one acting as a server and one acting as a client
2. GNS3
3. Wireshark
4. conntrack
5. iptables

This research is done in an isolated lab.

## Topology Info

<img width="1679" height="935" alt="image" src="https://github.com/user-attachments/assets/7cac0f69-d7fe-49ec-892a-d5ad9076b416" />


## Experiment 1

The goal of my first experiment is to see what a normal tcpdump handshake looks like because I've never touched a firewall. So later I will know the difference between retransmission, packet loss, blocked, DROP, etc.

<img width="1610" height="894" alt="image" src="https://github.com/user-attachments/assets/a54b141c-56d4-4a41-bc43-aa79e47ef67e" />

Server IP is 192.168.56.20/24. Client is 192.168.56.10/24. Configured it on netplay .yaml.

Ruleset

iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

iptables -A INPUT -p tcp --dport 5201 -j ACCEPT

Commands I used:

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
