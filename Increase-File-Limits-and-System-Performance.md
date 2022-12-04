add this to /etc/sysctl.conf
```
vm.swappiness=10

net.ipv4.tcp_window_scaling = 1
net.ipv4.tcp_mtu_probing = 1
net.ipv4.ip_forward = 1
net.ipv4.tcp_ecn = 1
net.core.default_qdisc = fq_pie
net.ipv4.tcp_congestion_control = bbr2
net.ipv4.tcp_fastopen = 0
net.ipv4.conf.default.rp_filter = 0
net.ipv4.conf.all.rp_filter = 0
net.ipv4.conf.all.route_localnet = 1
net.ipv4.tcp_keepalive_probes = 3
net.ipv4.tcp_keepalive_intvl = 30

fs.file-max = 200000

# Maximum Socket Receive Buffer. 16MB per socket - which sounds like a lot, but will virtually never consume that much. Default: 212992
net.core.rmem_max = 16777216
# Maximum Socket Send Buffer. 16MB per socket - which sounds like a lot, but will virtually never consume that much. Default: 212992
net.core.wmem_max = 16777216
# Increase the write-buffer-space allocatable: min 4KB, def 12MB, max 16MB. Default: 4096 16384 4194304
net.ipv4.tcp_wmem = 4096 12582912 16777216
# Increase the read-buffer-space allocatable: min 4KB, def 12MB, max 16MB. Default: 4096 16384 4194304
net.ipv4.tcp_rmem = 4096 12582912 16777216
net.ipv4.tcp_mem = 835042 12582912 16777216

# Tells the system whether it should start at the default window size only for new TCP connections or also for existing TCP connections that have bee$
net.ipv4.tcp_slow_start_after_idle = 0
# Allow reuse of sockets in TIME_WAIT state for new connections only when it is safe from the network stack’s perspective. Default: 0
net.ipv4.tcp_tw_reuse = 1
# Do not last the complete time_wait cycle. Default: 0
net.ipv4.tcp_tw_recycle = 1
# Minimum time a socket will stay in TIME_WAIT state (unusable after being used once). Default: 60
net.ipv4.tcp_fin_timeout = 30

# To allow for burst requests to be queued
net.core.somaxconn = 100000
# To increase the number of queued packets to the cpu
net.core.netdev_max_backlog = 200000

# Increase the number of watch handles available
fs.inotify.max_user_watches=524288

# Increase the tcp port range
net.ipv4.ip_local_port_range = 1024 65535

# Disable ipv6 if desired
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1

fs.aio-max-nr = 1048576
fs.file-max = 6815744

```

add this to /etc/security/limits.conf
```
* soft     nproc          200000
* hard     nproc          200000
* soft     nofile         200000
* hard     nofile         200000
YOUR_USERNAME soft     nproc          200000
YOUR_USERNAME hard     nproc          200000
YOUR_USERNAME soft     nofile         200000
YOUR_USERNAME hard     nofile         200000
root soft     nproc          200000
root hard     nproc          200000
root soft     nofile         200000
root hard     nofile         200000
```

add this to /etc/pam.d/common-session
```
session required pam_limits.so
```

To increase limits for mysql, run this command:
```
sudo systemctl edit mysql
```
and paste into it:
```
[Service]
  LimitNOFILE = 200000
```

Then, you will need to reboot for all to take effect or run:
```
sudo sysctl -p
```