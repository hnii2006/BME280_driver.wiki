Welcome to the BME280_driver wiki!

- How to install
"
    $ sudo apt-get install i2c-tools
    $ sudo adduser pi i2c
    $ i2cdetect -y 1
    $ git clone https://github.com/hnii2006/BME280_driver/
    $ make
"
- How to run
"
    $ ./bmetest
"