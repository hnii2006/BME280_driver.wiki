Welcome to the BME280_driver wiki!

Fork from Bosch and add a few line for Raspberry PI.

- Prepare for install

Enable i2c option in kernel module.

```
    $ sudo apt-get install i2c-tools
    $ sudo adduser pi i2c
    $ i2cdetect -y 1
```
Confirm that BME280 device is connected.
```
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- 76 -- 
```
Require wiringPI lib.
```
    $ git clone https://git.drogon.net/wiringPi
    $ cd wiringPi
    $ ./build
```
- How to install
```
    $ git clone https://github.com/hnii2006/BME280_driver/
    $ make
```
- How to run

```
    $ ./bmetest
```

```
---BME280 test---
R:76:d0,1:60:
R:76:88,26:f2:6d:9c:66:32:00:30:93:62:d5:d0:0b:e5:14:f4:ff:f9:ff:ac:26:0a:d8:bd:10:00:4b:

...

1003.840000 hPa,34.699219 %,30.510000 'C

...

```


