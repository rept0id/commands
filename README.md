# commands

## Funny

| `Command | Enviroments | Description | Favorite | 
|--- |--- |--- |--- |
| `curl parrot.live` | Linux | Shows a parrot dancing (parrot.live is a web address) | |

## Network

| `Command | Enviroments | Description | Favorite | 
|--- |--- |--- |--- |
| `traceroute {{ADDRESS}}` | Linux | Network path to {web addr} | * | 
| `traceroute -A {{ADDRESS}}` | Linux | Network path to {web addr}, with autonomous systems (BGP) | * | 
| `netstat` | Linux | Network statistics | |
| `arp -a` | Linux | Network devices recently communicated | * |
| `ip a` | Linux | Get IP interfaces | |
| `ip neigh` | Linux | Get IP neighbours | |
| `nslookup {{URL}} {{DNS server}}` | Linux | Query DNS server for a URL | |
| `dig @{{DNS server}} {{URL}}` | Linux | Query DNS server for a URL, detailed | |
| `resolvectl show-cache` | Linux | Shows DNS cache (systemd / systemd-resolve) | * |
| `resolvectl flush-caches` | Linux | Clears DNS cache (systemd / systemd-resolve) | * |
| `host -t MX {{ADDRESS}}` | Linux | Get info about email of address | |
| `host -t NS {{ADDRESS}}` | Linux | Get info about nameservers of address | |
| `echo -n -e 's' &#124; nc -u -w 2 {{IP}} {{PORT}} &#124; hexdump -C` | Linux | ASE protocol mostly for game servers. Port is usually main port + 123 | |
| `nmap -sn 192.168.1.0/24` | Linux | Devices on 192.168.1.0/24 subnet | * |
| `busybox httpd -f -p 3000` | Linux | HTTP server, Busybox; Port is optional; -f is for foreground, else it'll be daemon | * |
| `python3 -m http.server 3000` | Python | HTTP server, Python; Port is optional | * |
| `openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout {{NAME}}.key -out {{NAME}}.crt -subj "/CN={{ADDRESS}}" -addext "subjectAltName=IP:{{ADDRESS}}"` | Linux | Generate self-signed certificate | * |

## Docker

| `Command | Enviroments | Description | Favorite | 
|--- |--- |--- |--- |
| `docker system prune -a --volumes` | Linux | Docker remove everything, even volumes | * |
| `docker stats` | Linux | Docker resource monitor | |
| `docker run -it -p {{EXTERNAL PORT}}:{{INTERNAL PORT}} --rm {{IMAGE}}` | Linux | Docker run temporary (--rm) an image | * |

## Development

| `Command | Enviroments | Description | Favorite | 
|--- |--- |--- |--- |
| `python3 -m venv venv` | Python | Python virtual environment | * |
| `python3 -m http.server` | Python | Python HTTP server | * |
| `source venv/bin/activate` | Linux | Python activate virtual environment (Linux) | * |
| `.\venv\Scripts\activate` | Windows | Python activate virtual environment (Windows) | * |
| `pip freeze > requirements.txt` | Python | Python PIP modules list to files | * |
| `pip install -r requirements.txt` | Python | Install requirements | * |

## Git

| `Command | Enviroments | Description | Favorite | 
|--- |--- |--- |--- |
| `git init` | Git | Init | |
| `git remote -v` | Git | View which is the remote | |
| `git remote set-url origin git@github.com:{{REPOSITORY OWNER}}/{{REPOSITORY}}.git` | Git | Set remote (SSH) | * |
| `git clone git@github.com:{{REPOSITORY OWNER}}/{{REPOSITORY}}.git` | Git | Clone (SSH) | * |
| `git remote set-url origin https://github.com/{{REPOSITORY OWNER}}/{{REPOSITORY}}.git` | Git | Set remote (HTTP) | |
| `git clone https://github.com/{{REPOSITORY OWNER}}/{{REPOSITORY}}.git` | Git | Clone (HTTP) | |
| `git checkout -b {{NEW BRANCH NAME}}` | Git | New branch | * |
| `git log` | Git | Log | * |
| `git status` | Git | Status (tracked/untracked changes e.t.c) | * |
| `git checkout -p .` | Git | View all changes and get asked if you want them | * |
| `git checkout -p {{PATH}}` | Git | View file or directory changes and get asked if you want them | * |
| `git rebase -i {{COMMIT HASH}}` | Git | Squash (change pick to squash were wanted) | * |
| `git reset --hard {{COMMIT HASH}}` | Git | Reset | * |
| `git add .` | Git | Add all, don't use it | |
| `git add {{PATH}}` | Git | Add specific file or directory | |
| `git commit -m {{MESSAGE}}` | Git | Commit (new) | |
| `git commit --amend` | Git | Amend to previous commit (correction); You'll need to force push | * |
| `git push` | Git | Push | |

## System

| `Command | Enviroments | Description | Favorite | 
|--- |--- |--- |--- |
| `passwd` | Linux | Change password | * |
| `sudo apt --fix-broken install` | Linux | Fix missing dependencies (APT / Debian-based) | * |
| `which {{BINARY}}` | Linux | Where is a binary | * |
| `apt get install openssh-server` | Linux | Install openssh server (APT / Debian-based) | * |
| `ssh-keygen -t ed25519 -C "{{EMAIL}}"` | Linux | Generate SSH key | * |
| `screen -S {{NAME}}` | Linux | Opens a shell session that you can attach again later | * |
| `screen -r {{NAME}}` | Linux | Open a previously created with `screen` shell session | * |

## Linux Obsevatility Tools
 
| `Command | Enviroments | Description | Examples | Favorite |
|--- |--- |--- |--- |--- |
| `strace -c {{COMMAND}}` | Linux | System calls data for `ls` | `strace -c ls /tmp` | * |
| `ltrace {{COMMAND}}` | Linux | Library calls tracing | `ltrace ls` | * |
| `lsof -i :{{PORT}}` | Linux | Show processes using port | `lsof -i :80` | * |
| `pcstat {{INTERVAL (SEC.)}}` | Linux | Page cache statistics (1-second interval updates) | | |
| `pidstat {{PID}} {{INTERVAL (SEC.)}}` | Linux | Process-level CPU, I/O, memory stats | `pidstat -p 1234 2` | |
| `perf stat {{COMMAND}}` | Linux | Performance counters (CPU, I/O, memory bus) | `perf stat ls` | |
| `stap -v -c '{{eBPF CODE}}'` | Linux | SystemTap dynamic tracing | `stap -v -c 'probe kernel.function("sys_open") { printf("File opened: %s\n", arg1) }'` | |
| `lttng` | Linux | Linux Trace Toolkit Next Generation | `lttng create session1; lttng enable-event -a` | |
| `bcc-tools trace '{{eBPF CODE}}'` | Linux | eBPF tracing | `bcc-tools trace 'trace_open() { printf("File opened: %s\n", str(args->filename)); }'` | |
| `iostat -x {{INTERVAL (SEC.)}}` | Linux | I/O statistics | `iostat -x 2`| |
| `iotop -o` | Linux | I/O usage per active processes | | |
| `blktrace {{DEVICE}}` | Linux | Block I/O tracing | `blktrace /dev/sda` | |
| `swapoff` | Linux | Disable swap devices | `swapoff -a` (disable all swap) | |
| `ethtool` | Linux | Ethernet card settings | `ethtool eth0` (show settings for eth0) | |
| `snmpget` | Linux | SNMP data retrieval | `snmpget -v 2c -c public localhost system.sysName.0` | |
| `lldptool` | Linux | LLDP neighbor discovery | `lldptool get-tlv -n eth0` | |
| `ip` | Linux | Network configuration and stats | `ip addr show` (list network interfaces) | |
| `nicstat` | Linux | Network interface statistics | `nicstat 1` (1-second interval updates) | |
| `netstat` | Linux | Network connections, tables, stats | `netstat -tulnp` (show listening ports) | |
| `tcpdump` | Linux | Network packet capture | `tcpdump -i eth0 port 80` | * |
| `iptraf` | Linux | Interactive network traffic monitor | `iptraf-ng` (interactive mode) | |
| `tiptop (I/O Bus)` | Linux | Bus performance monitoring | `tiptop --bus io`, `tiptop --bus mem` | |
| `numastat` | Linux | NUMA policy statistics | `numastat -p 1234` (stats for PID 1234) | |
| `vmstat` | Linux | Virtual memory statistics | `vmstat 1` (1-second interval updates) | |
| `sbaltop` | Linux | System load and process monitoring | `sbaltop` (interactive mode) | |
| `free` | Linux | Memory usage (RAM, swap) | `free -h` (human-readable output) | * |
| `top| Linux | Real-time system and process monitoring | `top`, `top -p 1234` (monitor PID 1234) | * |
| `ps` | Linux | Process status snapshot | ps aux \| grep nginx | |
| `mpstat` | Linux | CPU utilization / Scheduler statistics | `mpstat -P ALL 1` (all CPUs, 1s interval) | * |
| `turbostat` | Linux | CPU frequency and power stats | `turbostat --quiet --show Busy%,Bzy_MHz,CoreTmp,PkgTmp,PkgWatt 1` | * |
| `rdmsr` | Linux | Read CPU MSR registers | `rdmsr -a 0x1a0` (read MSR 0x1a0 on all CPUs) | |
| `sar` | Linux | System activity reporter | `sar -u 1 5` (CPU usage, 1s interval, 5x) | |
| `dstat` | Linux | System resource statistics | `dstat -cdngy 1` (CPU, disk, net, mem, etc.) | |
| `sysdig` | Linux | System-level exploration and troubleshooting | `sysdig -c topprocs_cpu` (top CPU processes) | |
| `ss` | Linux | Socket statistics | `ss -tulnp` (list listening ports) | * |

> Thanks to [Bresnan Gregg](https://www.brendangregg.com) for his [Linux Observatility Tools cheatsheet](https://www.brendangregg.com/Perf/linuxperftools.png).

![Linux Perf Tools By (c) Brensan Gregg](linuxperftools-c-brendan-gregg.png)

## Databases

| `Command | Enviroments | Description | Favorite | 
|--- |--- |--- |--- |
| `sqlite3` | Linux | SQLite launch shell | |
| `sqlite3 {{DB PATH}}` | Linux | SQLite launch shell | |
| `sqlite3 {{DB PATH}} "PRAGMA journal_mode=WAL;"` | Linux | SQLite launch shell, WAL mode | |
| `sqlite3 {{DB PATH}} "{{QUERY}}"` | Linux | SQLite execute single query | |
| `.shell {{COMMAND}}` | SQLite3 | Execute system's shell command | |
| `.timer ON` | SQLite3 | Enable timer for queries | |
| `.headers ON` | SQLite3 | Enable showing headers for tables | |
| `.tables` | SQLite3 | Show tables | |
| `.schema` | SQLite3 | Show schema | |
| `.schema {{TABLE}}` | SQLite3 | Show schema for table | |
| `sqlite3_analyzer {{DB PATH}}` | Linux | SQLite analysis | * |

## DevOps Stuff

| `Command | Enviroments | Tags | Description | Favorite | 
|--- |--- |--- |--- |
| `cloud-init clean --logs --machine-id` | Linux | Proxmox | It resets cloud-init so the machine acts like a brand-new instance on its next boot | * |
| `systemctl enable --now qemu-guest-agent` | Linux | Proxmox | Enables quemu guest agent (needs install) (systemd) | * |

