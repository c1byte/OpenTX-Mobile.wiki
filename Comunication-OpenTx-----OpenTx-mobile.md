## Communication protocol
**ASCII communication for easy debug**
Start_Byte(@) + ID(2byte) + Size(2byte) + Data(2N_Byte) + CRC(2byte) + End_Byte(;)

## Use case 1. Current model setting
Opentx-mobile prepare model data ( size & CRC )
Send data as below
@ 10 FE XXXXXXXXXXXXXXXXXXXXXXXXXXX A4 ;

## Use case 2. Opentx sent status data
Opentx sent Channel state to openTx-mobile
@ 01 16 0000 00FF 00FF 00FF 00FF 00FF 00FF 00FF 00FF 00FF 00FF AA;


## ID table
### OpentTx to OpenTx-mobile
00 : Not Used
01 : Channel state
11 : R

### OpenTx-mobile to OpenTx
A0 : Not Used
A1 : 


