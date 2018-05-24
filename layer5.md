# Session (Layer 5)

A Torpedo message is sent as a series of 16-bit values encoded as voltages which vary linearly between 0V and ~+8V
The 16-bit value is interpreted as a positive binary integer, this is divided by 8192 and the resulting floating point value is used as the signal voltage.

Each 16-bit value is built as follows:

|bits|Content|
|----|-------|
|lsb ||
|0-7|Payload|
|8-11|Counter|
|12-13|Message part|
|14-15|Reserved (always 0)|
|msb||

A message has 3-parts a header, body and trailer
The message part bits are encoded as follows

|bit 13|bit 12|Message part|
|------|------|------------|
|0|0|No message is being sent|
|0|1|Header|
|1|0|Body|
|1|1|Trailer|

The Counter is a 4 bit value. The first packet in a message part has a counter value of 0. The counter value increments for each packet in the part. When the counter reaches a binary value of 1111, the next counter value will be 0000.

The Header is 16 packets long.
The payload in the first 4 packets is the 4 character appId which identifies the specific Torpedo Protocol for the message. Where an appId is shorter than 4 characters in length, the first character of the appId will appear in the first packet of the header. A 0 value payload will be used to pad the length of the appId to 4 packets.
The payload in the next 4 packets of the header is the length of the message body in packets. This length is a 32-bit binary value encoded across the 4 packets. The 5th packet of the header contains the most significant 8-bits of the message body length. The 8th packet of the header contains the least significant 8-bits of the message body length.

The remaining 8 packets of the header are reserved and should have 0 value payloads.