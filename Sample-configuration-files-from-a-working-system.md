The following are configuration files from my system. The SSIDs and passwords have been changed of course.

## Interface configuration file
Here is the interface configuration file from my system, the file name is:

`/opt/netperf/config/interfaces.json`

The file contents are:

```
{
        "configure_interfaces" : true,
        "test_exec_namespace" : "ns_enxb827eb16f253",
        "interfaces" : {
                "wlan0" : {
                        "type" : "wireless",
                        "wpa_supplicant_config" : "/etc/wpa_supplicant/wlan0.conf",
                        "ipv4_addr" : "10.1.2.101",
                        "ipv4_gw" : "10.1.2.1",
                        "namespace" : "ns_wlan0",
                        "alias" : "if_2.4GHz"
                },
                "wlxf48ceb9b7044" : {
                        "type" : "wireless",
                        "wpa_supplicant_config" : "/etc/wpa_supplicant/wlxf48ceb9b7044.conf",
                        "ipv4_addr" : "10.1.2.102",
                        "ipv4_gw" : "10.1.2.1",
                        "namespace" : "root",
                        "alias" : "if_5GHz"
                },
                "enxb827eb16f253" : {
                        "type" : "ethernet",
                        "ipv4_addr" : "10.1.2.100",
                        "ipv4_gw" : "10.1.2.1",
                        "namespace" : "ns_enxb827eb16f253",
                        "alias" : "if_lan"
                }
        },
        "bandwidth_monitor_bridge" : {
                "configure" : true,
                "namespace" : "bwmonitor",
                "bridge_name" : "bwmonitor",
                "modem_interface" : "enxd03745448f0c",
                "router_interface" : "enxd0374550b94b"
        }
}
```
## wpa_supplicant files for wireless network interfaces

### 2.4GHz network adapter:

`/etc/wpa_supplicant/wlan0.conf`

#### File contents:
```
ctrl_interface=DIR=/var/run/wpa_supplicant
update_config=1

network={
        ssid="MY_2.4GHZ_WIFI"
        psk="supersecretpwd"
}
```
### Dual band wireless adapter

`/etc/wpa_supplicant/wlxf48ceb9b7044.conf`

#### File contents:

```
ctrl_interface=DIR=/var/run/wpa_supplicant
update_config=1

network={
        ssid="MY_5GHZ_WIFI"
        psk="supersecretpwd"
}
```

