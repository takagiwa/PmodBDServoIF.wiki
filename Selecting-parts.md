# USB MicroB connector

mainly for single ended, half duplex. without power supply for servo motor but need level converter.

## Virtical

Molex 105133-0031, 105133-0001, 105133-0011, Wurth Elektronik 614105150721

# Signal level converter

TI SN74LVC1T45DBVR (bidirectional) ~~or 2x SN74LV1T126 (unidirectional with 3-state)~~

Original was TXS0102. It has +/-50mA for Continuous output current. But two above have only +/-25mA.

# SMD parts size

_ 0805.

# LED

Pmod power monitor, Level converter power monitor and Servo power monitor.

# Servo motor connector

ZH type

# Voltage regulator (level converter)

OnSemi MC7805CDTRKG.

needs 0.33uF pol on input and 0.1uF or lower on output.

TI SOC type not supports 12V Vin.

# Voltage regulator (servo motor)

TI TPS565201DDCT

Use EN pin to disable power supply (Take care about power input from servo connector. Absolute maximum of VFB is 6.5V via R(vfb).).

External inductor required.

Refer EVM layout http://www.ti.com/jp/lit/an/slva922/slva922.pdf

10kohm to EN. 

Vout = 0.76 * (1+R1/R2) = 7.

7 / 0.76 = 1 + R1/R2

(7/0.76)-1 = R1/R2 = 8.2105 = 54.9k/10k.

L1 = 3.3 or ~4.7uH

C8+C9 (output) = 20 ~ 68uF

ceramic 10u+10u+0.1u for input

0.1uF between VBST to SW

# Power connector

JST B2P-VH 2x3.96mm_Vertical
