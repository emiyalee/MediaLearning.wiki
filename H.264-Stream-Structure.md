# H.264流结构

	SODB  + RBSP trailing bits    =  RBSP

	NAL header(1 byte)      +      RBSP   = NALU

## NALU

NALU格式分为2类，VCL和non-VCL，总共有19种不同的NALU格式
每个NALU包都可以被单独的解析和处理，
bit0：一定是off的，
bit1-2：指定了这个NALU是否被其他NALU引用
bit3-bit7:NALU类型

## Annex B

	Start Code Prefix(3 bytes)  +   NALU  +  Start Code Prefix(3 bytes)  +   NALU   + ...+  = H.264BitsStream

### Start Code Prefix

Annex B格式用起始码来区分包的NALU的边界：0x000001或者0x00000001。
4字节类型的开始码通常只用于标识流中的随机访问点，如SPS PPS AUD和IDR，然后其他地方都用3字节类型的开始码以减少数据量。

### FFmpeg extradata

指定生成全局头时，码流中不再携带SPS和PPS信息

	Start Code Prefix(3 bytes)  +   SPS  +  Start Code Prefix(3 bytes)  +   PPS

### 应用

Annex B格式通常用于实时的流格式，比如说传输流，通过无线传输的广播、DVD等。
在这些格式中通常会周期性的重复SPS和PPS包，经常是在每一个关键帧之前，因此据此建立解码器可以一个随机访问的点，这样就可以加入一个正在进行的流，及播放一个已经在传输的流。

## AVCC

	[AVCC 头部对象 +]NALU Length + NALU + NALU Length + NALU + NALU Length + NALU.... [+ AVCC 头部对象]

### NALU Length

1、2或4字节，由头部对象的字段指定

### AVCC头部对象 

	bits      
	8   version ( always 0x01 )  
	8   avc profile ( sps[0][1] )  
	8   avc compatibility ( sps[0][2] )  
	8   avc level ( sps[0][3] )  
	6   reserved ( all bits on )  
	2   NALULengthSizeMinusOne    // 这个值是（前缀长度-1），值如果是3，那前缀就是4，因为4-1=3  
	3   reserved ( all bits on )  
	5   number of SPS NALUs (usually 1)  
	repeated once per SPS:  
	  16     SPS size  
	  variable   SPS NALU data  
	8   number of PPS NALUs (usually 1)  
	repeated once per PPS  
	  16    PPS size  
	  variable PPS NALU data 
	  
### FFmpeg extradata

	AVCC头部对象

### 应用

AVCC格式的一个优点是在开始配置解码器的时候可以跳到流的中间播放，这种格式通常用于可以被随机访问的多媒体数据，如存储在硬盘的文件。也因为这个特性，MP4、MKV、FLV通常用AVCC格式来存储。