# ! Spoilers Ahead !

Please do not use this to cheat, this is mainly used so I don't forget the protocol spec as I develop the project.

The general control flow is as follows:

Client -- Hello -> Server  
Client <-- SID --- Server  
Client --- CMD --> Server  
Client <-- ... --> Server  
Client -- Exit --> Server  

## Header

Every packet is prefixed with the header.

| DataLen | Type | SID | Data |
| ------- | ---- | --- | ---- |
| 2 Bytes | 1 Byte | 4 Bytes | `DataLen` Bytes |

* `DataLen` - Length of the data.
* `Type` - Type of packet being sent.
* `SID` - Session ID. Zero if one has not been provided.
* `Data` - Data for the type of packet sent.

## Hello

### Request:

No data.

### Response

| SID |
| --- |
| 2 Bytes |

## Check Balance

Check your balance.

### Request

| Flag |
| ---- |
| 1 Byte |

* `Flag` - What format to receive the flag in. For example, pretty may be a string of `$100.00` and raw may be a float of `100.00`.

### Response
| Len | Data |
| --- | ---- |
| 1 Byte | `Len` Bytes |

* `Len` - Length of the data.
* `Data` - Balance in the format specified by `Flag` in the request.

## Store

Get list of items for sale and their prices.

### Request

No data.

### Response

| ID | NameLen | Name | DescLen | Desc | ... |
| -- | ------- | ---- | ------- | ---- | --- |
| 2 Bytes | 1 Byte | `NameLen` Bytes | 2 Bytes | `DescLen` Bytes | Next Item ... |

For the response, an item is defined as the following fields together:

* `ID` - Item ID.
* `NameLen` - Length of the item's name.
* `Name` - Item's name.
* `DescLen` - Length of the item's description.
* `Desk` - Item's description.

Items put sequentially one after another up to the length of `DataLen` in the header.

## Buy

Buy an item from the store.

### Request

| Len | Item