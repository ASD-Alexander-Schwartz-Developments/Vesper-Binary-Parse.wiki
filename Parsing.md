# Parsing Binary Files

***

First stage of data decoding extract metadata from the raw binary files depending on file type. File type is determined in the letter of file name. All raw files names have the same naming convention of XXXC.bin where XXX stands for any number of digits for incremental raw file enumeration while C stands for alphabetic character (A-Z) representing file type.    

## Supported file types
* G - GPS  
* U - Audio  
* U0,U1,U2,U3 - Audio files specific to multichannel recorders such as KOL. The numbers represents audio channel number.   
* M - IMU Modules   
* E - Biopotential (EEG/ECG/EMG)   
* R - Temperature & Humidity   
* L - Ambient Light 
* X - Proximity
* O - Log
* S - Analog DAQ
* C - Thermal Camera   



## Raw binary file format (Applicable for all but Camera, GPS, Proximity):  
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


## Raw GPS binary file format (XXG.bin):  
GPS Binary file always starts with 1024 byte metadata header followed by I/Q samples raw data.
The first stage is to extract metadata and save the data file inside a dedicated folder that will contain all I/Q sample files with file name structured as follows: `snap.YYYY_MM_dd_hh_mm_ss_GC0.dat`.
The data and time integrated in file name should be extracted from the metadata structure. Time abd date accuracy is critical for successful GPS decoding.

The metadata should always start with a binary header structure of 16 Bytes identifiable by 32bit magic word indicating start of metadata = `0xA55AA55A`.

### GPS Raw File Binary Header Structure
`| [ 32bit - Magic Word | 32bit - Time Structure | 32bit - Date Structure | 16bit - Subsecond Fraction | 16bit - Subsecond ] |`    

### Time Structure (LE)
* Hours - 8bit  
* Minutes - 8bit  
* Seconds - 8bit  
* N/A - 8bit  

### Date Structure (LE)
* N/A - 8bit  
* Month - 8bit  
* Day - 8bit  
* Year - 8bit  

It's unnecessary to extract subsecond information thus it's calculation method is not stated here.

All I/Q samples should be byte swapped before saving into resulting .dat file - see below pseudo code for exact guidance.


### C# pseudocode for decoding GPS raw file Header:

                    DateTime timestamp = binHeader.HeaderTimestamp;

                    string wn = String.Format("{0}{1}{2,4:D4}_{3,2:D2}_{4,2:D2}_{5,2:D2}_{6,2:D2}_{7,2:D2}_GC0.dat",
                        new object[] {
                                    OutputFolder + Path.DirectorySeparatorChar, "snap.", timestamp.Year, timestamp.Month, 
                            timestamp.Day, timestamp.Hour, timestamp.Minute, timestamp.Second});

                    if (!File.Exists(wn))
                    {
                        for (int i = snap_offset; i < databuffer.Length; i += 4)
                        {
                            byte l0 = databuffer[i];
                            byte l1 = databuffer[i + 1];
                            byte l2 = databuffer[i + 2];
                            byte l3 = databuffer[i + 3];

                            UInt32 temp = (UInt32)(((UInt32)(l0) + (UInt32)(l1 << 8) + (UInt32)(l2 << 16) + (UInt32)(l3 << 24)));

                            temp = SwapWords(temp);

                            databuffer[i] = ((byte)(temp & 0xFF));
                            databuffer[i + 1] = ((byte)(temp >> 8));
                            databuffer[i + 2] = ((byte)(temp >> 16));
                            databuffer[i + 3] = ((byte)(temp >> 24));
                        }

                        FileStream datsnap = File.Create(wn);
                        datsnap.Write(databuffer, snap_offset, (int)(databuffer.Length - snap_offset));
                        datsnap.Close();
                        result = (int)(databuffer.Length - snap_offset);
                    }
                    else
                    {
                        result = 1;
                    }

