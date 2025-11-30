# Parsing Binary Files

***

First stage of data decoding extract metadata from the raw binary files.  

## Raw binary file format:  
`| 128 Byte - File Header | [ 16 Byte - Binary Header | data .... | 16 Byte - Optional Sync | data ... | 16 Byte - Binary Footer ] |`

Each raw binary file start with 128 Byte File Header identifiable by the following 32bit signature:  
`File Header=0xDEAFDAC0` Note: in certain situations there might be data before the signature, such data should be trimmed and discarded.
The following information is structured in blocks where each block represents a sequential data set (marked in brackets). Each block is started with `Binary Header` followed by any combination of raw data bytes and synchronization timestamps `Sync Headers` and ends with `Binary Footer`. There can be several such blocks in single raw file. Time gaps can be found in between such blocks where's the recording was continues, such a gap is usually small ( < 200ms) or large in case it was defined by specific `Window Rate - Window Length` ratio configuration.

### File Header Structure  
File Header contains the following information:  
* Device Unique Identifier - 32bit  
* Device Name - 16 x 8bit ASCII formatted  
* Firmware version - 16bit  
* Hardware version - 16bit  
* Sampling Rate - 32bit  
* Window Rate - 32bit  
* Window Length - 32bit  
* Bitmask - 32bit  
* Configuration Data 0 - 32bit  
* Configuration Data 1 - 32bit  
* Configuration Data 2 - 32bit  
* Configuration Data 3 - 32bit  

### C# pseudocode for decoding File Header:
 

            if (data != null && data.Length >= FILE_HEADER_LENGTH)
            {
                int i = 0;

                UInt32 pmbl = ((UInt32)data[i++]) + ((UInt32)data[i++] << 8) + ((UInt32)data[i++] << 16) + ((UInt32)data[i++] << 24);

                if(pmbl == FILE_HEADER_PREAMBLE)
                {
                    original_bytes = new byte[FILE_HEADER_LENGTH];

                    Array.Copy(data, original_bytes, FILE_HEADER_LENGTH);

                    this.preamble = pmbl;

                    this.uid = ((UInt32)data[i++]) + ((UInt32)data[i++] << 8) + ((UInt32)data[i++] << 16) + ((UInt32)data[i++] << 24);
                    this.name = Encoding.ASCII.GetString(data, i, MAX_DEVICENAME_LEN);
                    i += MAX_DEVICENAME_LEN;

                    this.fwid = (UInt16)((UInt16)((UInt16)data[i++]) + ((UInt16)data[i++] << 8));
                    this.hwid = (UInt16)((UInt16)((UInt16)data[i++]) + ((UInt16)data[i++] << 8));
                    this.sampling_rate = ((UInt32)data[i++]) + ((UInt32)data[i++] << 8) + ((UInt32)data[i++] << 16) + ((UInt32)data[i++] << 24);
                    this.window_len = ((UInt32)data[i++]) + ((UInt32)data[i++] << 8) + ((UInt32)data[i++] << 16) + ((UInt32)data[i++] << 24);
                    this.window_rate = ((UInt32)data[i++]) + ((UInt32)data[i++] << 8) + ((UInt32)data[i++] << 16) + ((UInt32)data[i++] << 24); 
                    this.bitmask = ((UInt32)data[i++]) + ((UInt32)data[i++] << 8) + ((UInt32)data[i++] << 16) + ((UInt32)data[i++] << 24);
                    this.config_data0 = ((UInt32)data[i++]) + ((UInt32)data[i++] << 8) + ((UInt32)data[i++] << 16) + ((UInt32)data[i++] << 24);
                    this.config_data1 = ((UInt32)data[i++]) + ((UInt32)data[i++] << 8) + ((UInt32)data[i++] << 16) + ((UInt32)data[i++] << 24);
                    this.config_data2 = ((UInt32)data[i++]) + ((UInt32)data[i++] << 8) + ((UInt32)data[i++] << 16) + ((UInt32)data[i++] << 24);
                    this.config_data3 = ((UInt32)data[i++]) + ((UInt32)data[i++] << 8) + ((UInt32)data[i++] << 16) + ((UInt32)data[i++] << 24);
                }
            }



(All data is saved in Little Endian format)