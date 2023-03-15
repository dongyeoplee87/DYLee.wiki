# DLT Extended Network Trace

- [github](https://github.com/COVESA/dlt-daemon/blob/master/doc/dlt_extended_network_trace.md)

## Introduction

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

- Packet의 format

Value | Description | Type
:--- | :--- | :---
NWTR | Package identifier | STRING
header | nw_trace header and it's length | RAW
size | Original size of the message | UINT
payload | The truncated nw_trace payload | RAW

## Segmented messages

User는 아래의 비동기 함수를 통해 segmented message를 보냄

` void dlt_user_trace_network_segmented(DltContext *handle, DltNetworkTraceType nw_trace_type, uint16_t header_len, void *header, uint16_t payload_len, void *payload) `

비동기 함수이기 때문에 thread를 실행시키고 즉시 return함


## Segmented start packet

The first packet in the stream is the header:

Value | Description | Type
:--- | :--- | :---
NWST | Package identifier | STRING
streamhandle | Unique identifier for all packages in the stream | UINT
header | nw_trace header and it's length | RAW
payloadsize | Size of the complete payload in this stream | UINT
segmentcount | Number of segments to follow | UINT
segmentlen | Size of one segment | UINT

## Data segment

After the header, follows a stream of data segments.

Value | Description | Type
:--- | :--- | :---
NWCH | Package identifier | STRING
streamhandle | Unique identifier for all packages in the stream | UINT
sequence | Sequence number of this segment | UINT
data | One segment of the original nw_trace | RAW

## End packet

After all the segments have been sent, an End identifier is sent.

Value | Description | Type
:--- | :--- | :---
NWEN | Package identifier | STRING
streamhandle | Unique identifier for all packages in the stream | UINT