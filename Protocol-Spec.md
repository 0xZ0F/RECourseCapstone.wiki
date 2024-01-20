# ! Spoilers Ahead !

Please do not use this to cheat, this is mainly used so I don't forget the protocol spec as I develop the project.

## Protocol Spec

Client -- Hello -> Server  
Client <-- SID --- Server  
Client --- CMD --> Server  
Client <-- ... --> Server  
Client -- Exit --> Server  

### Header

Every packet is prefixed with the header.

| DataLen | Type | SID | Data |
| ------- | ---- | --- | ---- |
| 2 Bytes | 1 Byte | 4 Bytes | `DataLen` Bytes |

* `DataLen` - Length of the data.
* `Type` - Type of packet being sent.
* `SID` - Session ID. Zero if one has not been provided.
* `Data` - Data for the type of packet sent.

### Hello

#### Request:
No data.

#### Response

| SID |
| --- |
| 2 Bytes |