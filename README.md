# C++ Network Packet Sniffer (libpcap)

## Features
- Capture live packets on an interface
- Support BPF filter expression (e.g., "tcp and port 80")
- Print human-readable summary (timestamp, src/dst IP:port, protocol, length)
- Print truncated payload (hex + ASCII)
- Optionally save captured packets to a pcap file

## Requirements
- Linux/macOS with libpcap (on Debian/Ubuntu: `sudo apt install libpcap-dev`)
- Build: `make`
- Run with root privileges (to capture on interfaces): `sudo ./net_sniffer -i eth0 -f "tcp port 80" -c 100 -w out.pcap`

## Examples
- Capture indefinitely on `eth0`:
  `sudo ./net_sniffer -i eth0`
- Capture 200 packets with filter:
  `sudo ./net_sniffer -i wlan0 -f "tcp and port 443" -c 200`
- Save to file:
  `sudo ./net_sniffer -i eth0 -w capture.pcap`

## Notes
- On Windows, install Npcap and compile with a Windows-compatible pcap library and headers; some header includes may differ.
- Use this only on networks/machines you are authorized to monitor.
