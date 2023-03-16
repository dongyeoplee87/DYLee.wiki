# DLT Network Trace

Network message도 보낼 수 있음. Header의 ptr와 size, Payload의 ptr과 size가 필요

```
/**
 * Definitions for  dlt_user_trace_network/DLT_TRACE_NETWORK()
 * as defined in the DLT protocol
 */
typedef enum
{
    DLT_NW_TRACE_IPC = 0x01,                /**< Interprocess communication */
    DLT_NW_TRACE_CAN = 0x02,                /**< Controller Area Network Bus */
    DLT_NW_TRACE_FLEXRAY = 0x03,            /**< Flexray Bus */
    DLT_NW_TRACE_MOST = 0x04,               /**< Media Oriented System Transport Bus */
    DLT_NW_TRACE_RESERVED0 = 0x05,
    DLT_NW_TRACE_RESERVED1 = 0x06,
    DLT_NW_TRACE_RESERVED2 = 0x07,
    DLT_NW_TRACE_USER_DEFINED0 = 0x08,
    DLT_NW_TRACE_USER_DEFINED1 = 0x09,
    DLT_NW_TRACE_USER_DEFINED2 = 0x0A,
    DLT_NW_TRACE_USER_DEFINED3 = 0x0B,
    DLT_NW_TRACE_USER_DEFINED4 = 0x0C,
    DLT_NW_TRACE_USER_DEFINED5 = 0x0D,
    DLT_NW_TRACE_USER_DEFINED6 = 0x0E,
    DLT_NW_TRACE_RESEND = 0x0F,             /**< Mark a resend */
    DLT_NW_TRACE_MAX                        /**< maximum value, used for range check */
} DltNetworkTraceType;
```

DLT_TRACE_NETWORK(mycontext, DLT_NW_TRACE_CAN, headerlen, header, payloadlen, payload);
Note that when DLT_NETWORK_TRACE_ENABLE is disabled, the mqueue.h will not be included.

# DLT Extended Network Trace

- [github](https://github.com/COVESA/dlt-daemon/blob/master/doc/dlt_extended_network_trace.md)

## Introduction

Network message를 보내고 싶은데 메세지가 [DLT_USER_BUF_MAX_SIZE](https://github.com/COVESA/dlt-daemon/blob/master/src/lib/dlt_user.c#L846) Byte를 넘는다면 더 작은 단위로 세분화 할 필요가 있음.
Extended network trace는 user에게 *DLT 최대 크기를 초과하는 메세지*를 보내거나 자를 수 있게 해 줌

활성화 시 아래 함수를 통해 사용 가능

- mq_open
- mq_close
- mq_unlink
- mq_send
- mq_receive

## Protocol

메세지를 잘랐다면 special message로 포장을 해 주어야 함. 여기에는 message가 잘렸고, 원래 사이즈는 얼마다 라는 정보가 있음. 이를 `Segmented message`로 칭함

`Segmented message`들은 package stream으로 보내지는데, stream의 시작은 unique handle/data size/segment 갯수 등의 정보가 포함되어 있음
각 Segment마다 stream handle/segment sequence number/data/data length가 포함되어 있음

모두 보냈으면 end of stream을 뜻하는 패킷을 하나 더 보내서 마무리 함

## Truncated package

- Truncated message는 아래 함수로 보내짐

` int dlt_user_trace_network_truncated(DltContext *handle, DltNetworkTraceType nw_trace_type, uint16_t header_len, void *header, uint16_t payload_len, void *payload, int allow_truncate) `

## Segmented messages

User는 아래의 비동기 함수를 통해 segmented message를 보냄

` void dlt_user_trace_network_segmented(DltContext *handle, DltNetworkTraceType nw_trace_type, uint16_t header_len, void *header, uint16_t payload_len, void *payload) `

비동기 함수이기 때문에 thread를 실행시키고 즉시 return함

![Segment](https://github.com/dongyeoplee87/DYLee/blob/master/PlantUML/DLT/%5BSCENE%5DDLT_NETWORK_TRACE_ENABLE.png)