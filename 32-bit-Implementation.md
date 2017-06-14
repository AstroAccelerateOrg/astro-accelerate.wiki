**32 bit Implementation**

The code now reads 32 bit filterbank files. The data in the files are re-scaled to an unsigned short (16 bit value between 0 and 65535). This is achieved by...

1. Finding the maximum and minimum values in the input 32 bit filterbank files.
2. Next a binning value is calculated according to bin = (max - min) / 65535
3. Filterbank data are then read from the file and stored as an unsigned short using the following conversion:
16 bit value = (32 bit value - minimum) / bin

**Results**

This image shows a comparison of two filterbank files creates using sigproc fake. The only difference is one is 32 bit, the other 16 bit.

[[/images/32bit/Screenshot at 2017-06-14 21-39-44.png]]
 
