# Enable Uart
* /boot/config.txt enable_uart=1
* /boot/config.txt dtoverlay=pi3-disable-bt
# FTP server
* https://sites.google.com/site/raspberrypidiy/pc-to-rpi/vsftpd
# WLAN Setup
* /etc/wpa_supplicant/wpa_supplicant.conf
<pre>
network={
        ssid="foo"
        psk="1234567890123"
        proto=RSN
        key_mgmt=WPA-PSK
        pairwise=CCMP
        auth_alg=OPEN
}
</pre>
# Enable SSH
* https://www.raspberrypi.org/documentation/remote-access/ssh/