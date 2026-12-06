# Suricata integration — selected terminal evidence

6 December 2026, CET unless explicitly UTC. Excerpts transcribed from the operator's terminal outputs; not a full terminal transcript.

## Initial reachability and controlled access

WEB01 Nginx: active, listening on 10.10.20.10:80. Local HTTP request returned 200. UFW active, default deny incoming; only SSH from 10.10.30.254 allowed. WS01 HTTP timed out until a temporary per-host HTTP allow rule was added to both pfSense and WEB01 UFW.

WS01: normal GET / returned 200; GET /soc-test returned 404 (17:58:56 GMT). FW01 EVE contained SID 1000001 at 18:58:56.369646+0100, action allowed, source 10.10.10.100:60600, destination 10.10.20.10:80. See M36.

## Transport diagnosis and fix

SOC01 received 14 MiB initially. Rsyslog was listening on 10.10.30.10:514 UDP and :5514 TCP. Before the fix, the latest 20 lines alternated between these lengths and beginnings:

```text
Length: 8096 | Start: {"timestamp":"2026-12-06T19:41:10.903652+0100","event_type":"stats","stats":{"up
Length: 884 | Start: ,"parser":0,"internal":0},"bittorrent-dht":{"alloc":0,"parser":0,"internal":0},"
```

Last 1,000 lines before fix: 1 alert, 4 dns, 2 fileinfo, 44 flow, 2 http, 946 INVALID_JSON, 1 tls. These are line counts, not counts of lost events. After adding global(maxMessageSize="64k") and restarting Rsyslog, syntax validation succeeded and the last five stats messages each measured 8,981 characters; jq parsed the new stats records. The mixed historical file was renamed and later compressed.

Wazuh collector startup:

```text
2026/12/06 19:48:18 wazuh-logcollector: INFO: (1950): Analyzing file: '/var/log/suricata/eve.json'.
```

## Positive tests and rotation

WS01 normal GET / returned 200 at 18:50:34 GMT; GET /soc-test returned 404 at 18:50:39 GMT. Matching EVE, indexed JSON and Wazuh manager alert excerpts are in this directory.

SOC01 forced Logrotate at 19:56: eve.json renamed to eve.json.1; new mode 0640 uid 103 gid 4; postrotate HUP executed. New active file 8.8 KiB, archive 539 KiB; stats at 19:56:31.111109+0100 parsed. logrotate.timer active.

FW01 observed before scheduled rotation (20:01):
```text
241703 -rw-r--r--  1 root wheel   15M Dec  6 20:01 /var/log/suricata/suricata_em361772/eve.json
```

After automatic rotation:
```text
241744 -rw-r--r--  1 root wheel  8.8K Dec  6 20:05 /var/log/suricata/suricata_em361772/eve.json
241703 -rw-r--r--  1 root wheel   15M Dec  6 20:04 /var/log/suricata/suricata_em361772/eve.json.2026_1206_2005
```

SOC01 observed consecutive stats at 20:04:51, 20:05:01, 20:05:11 and 20:05:21 plus a flow at 20:05:10, with no manual Syslog-ng restart. A fresh GET /soc-test at 19:07:24 GMT returned 404 and generated the second EVE and Wazuh alert.

## Segmentation restored and regression

After removing the temporary pfSense rule, before removing the UFW rule, WS01 curl timed out (5007 ms). Normalized firewall log:

```text
Dec  6 20:11:39 fw01.corp.example.test filterlog[16647]: 1,105,,1795620933,em2,match,block,in,4,0x0,,128,25025,0,DF,6,tcp,52,10.10.10.100,10.10.20.10,64500,80,0,S,1327225527,,65535,,mss;nop;wscale;nop;nop;sackOK
```

WEB01: UFW rule deleted; only 10.10.20.10 22/tcp ALLOW IN from 10.10.30.254 remained.

At approximately 20:14, all five services (wazuh-manager, wazuh-indexer, wazuh-dashboard, filebeat, rsyslog) returned active. Agents 001 WS01, 002 DC01, 003 WEB01 all Active. Current filter.log also contained fresh management pass entries. Last 100 EVE lines: 2 alert, 2 fileinfo, 15 flow, 2 http, 79 stats; 0 INVALID_JSON. This is a sample, not a full loss audit. Root filesystem 118G size, 26G used, 87G available, 23% used.

Final cleanup (20:17):
```text
total 1.9M
-rw-r----- 1 syslog adm 217K Dec  6 19:46 eve-before-fix.json.gz
-rw-r----- 1 syslog adm 1.2M Dec  6 20:17 eve.json
-rw-r----- 1 syslog adm 539K Dec  6 19:56 eve.json.1
```

The historical gzip remains outside automatic rotation. Raw logs are not published.
