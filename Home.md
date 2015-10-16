## can control the following eltako devices

FUD14, FUD14-800 W, FUD61NP, FUD61NPN, FUD71,
FSG14/1-10V, FSG71/1-10V, FSUD-230V


## technical details

Direct transfer of dimming value from 0 to 100%, similar to    
FUNC=38, Command 2 (like EEP A5-38-08).    
ORG = 0x07    
Data_byte3 = 0x02    
Data_byte2 = dimming value in % from 0 to 100 dec.    
Data_byte1 = dimming speed    
0x00 = the dimming speed set on the dimmer is used.    
0x01 = very fast dimming speed .... to ...    
0xFF = very slow dimming speed    
Data_byte0 =
DB0_Bit3 = LRN Button (0 = teach-in telegram, 1 = data telegram)    
DB0_Bit0 = 1: Dimmer ON, 0: Dimmer OFF.    
DB0_Bit2 = 1: Block dimming value, 0: Dimming value not blocked    
    
    
Teach-in telegram BD3..DB0 must look like this: 0x02, 0x00, 0x00, 0x00    
Data telegrams BD3..DB0 must look like this, for example:    
0x02, 0x32, 0x00, 0x09 (dimmer on at 50% and internal dimming speed)    
0x02, 0x64, 0x01, 0x09 (dimmer on at 100% and fastest dimming speed)    
0x02, 0x14, 0xFF, 0x09 (dimmer on at 20% and slowest dimming speed)    
0x02, 0x.., 0x.., 0x08 (dimmer off)    
