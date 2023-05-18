Reference : https://github.com/COVESA/dlt-daemon/blob/master/doc/dlt_multinode.md

# Overview

## 용어 정리
* Multinode : 다른 OS에서 동작하는 DLT끼리 연결이 가능
* Gateway node : Passive node와 DLT viewer와 연결되어 있는 중앙 노드
* Passive node : Gateway node와 연결되어 있는 노드
* 데이터 흐름
    - Log : Passive node -> Gateway node -> DLT Viewer
    - Control : Passive node <- Gateway node <- DLT Viewer

![ExternalView](https://github.com/COVESA/dlt-daemon/raw/master/doc/images/dlt-multinode.png)

# Configuration
dlt.conf 에서 ECU ID와 연결정보 작성

**dlt.conf**
```
########################################################################
# Gateway Configuration                                                #
########################################################################
# Enable Gateway mode (Default: 0)
GatewayMode = 1

# Read gateway configuration from another location
GatewayConfigFile = /tmp/dlt_gateway.conf
```

**dlt_gateway.conf**

Reference : https://github.com/COVESA/dlt-daemon/blob/master/doc/dlt_gateway.conf.5.md

```
[General]
; Time interval for reconnection to passive Node in second.
; Interval=1

[PassiveNode1]
IPaddress=192.168.2.11
; TCP port. Default 3490 is used if no port is specified.
; Port=3490
; passive nodes ECU identifier. Mandatory.
EcuID=ECU2
; Try connect to passive Node on DLT Daemon startup. Default OnStartup if not specified.
; Connect=OnStartup

; Stop connecting to passive node, if not successful after 10 retries.
; Set to 0 for endless retry.
Timeout=10

; Send following control messages after connection is established
; SendControl=0x03,0x04,0x13
; Send Serial Header with control messages. Value in dlt.conf is used as default if not specified.
; SendSerialHeader=0
; Send following control messages periodically (<control:interval[in seconds]>)
; SendPeriodicControl=0x03:5,0x13:10


; Supported Control messages:
; DLT_SERVICE_ID_GET_LOG_INFO                    0x03
; DLT_SERVICE_ID_GET_DEFAULT_LOG_LEVEL           0x04
; DLT_SERVICE_ID_GET_SOFTWARE_VERSION            0x13
```

Connect type
* OnStartup : Gateway DLT Daemon 시작 시 연결 시도
* OnDemand : Connection request를 받을 시 Gateway DLT Daemon에서 연결 시도