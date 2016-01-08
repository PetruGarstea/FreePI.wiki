```bash
1. git clone git://github.com/kientzle/crochet-freebsd.git /root/crochet
2. git clone git://github.com/gonzoua/u-boot-pi.git /root/crochet/u-boot-rpi
3. svn checkout https://svn0.us-west.freebsd.org/base/head /usr/src
4. cd /usr/src && make XDEV=arm XDEV_ARCH=armv6 xdev xdev-links
5. cd /root/crochet

6. cat > config.sh

board_setup RaspberryPi
option AutoSize
customize_freebsd_partition () {
    pw moduser root -V ${BOARD_FREEBSD_MOUNTPOINT}/etc/ -w yes
    sed -i '' 's/^#PermitRootLogin.*/PermitRootLogin yes/' ${BOARD_FREEBSD_MOUNTPOINT}/etc/ssh/sshd_config
    sed -i '' '/^ifconfig_ue0/d' ${BOARD_FREEBSD_MOUNTPOINT}/etc/rc.conf
    echo 'ifconfig_ue0="inet 192.168.1.100/8"' >> ${BOARD_FREEBSD_MOUNTPOINT}/etc/rc.conf
    echo 'defaultrouter="192.168.1.1"' >> ${BOARD_FREEBSD_MOUNTPOINT}/etc/rc.conf
    echo 'ntpd_enable="YES"' >> ${BOARD_FREEBSD_MOUNTPOINT}/etc/rc.conf
    echo 'ntpd_sync_on_start="YES"' >> ${BOARD_FREEBSD_MOUNTPOINT}/etc/rc.conf
    echo 'nameserver 192.168.1.1' >> ${BOARD_FREEBSD_MOUNTPOINT}/etc/resolv.conf
    echo 'hw.bcm2835.sdhci.hs="0"' >> ${BOARD_FREEBSD_MOUNTPOINT}/boot/loader.conf
    cp ${BOARD_FREEBSD_MOUNTPOINT}/usr/share/zoneinfo/America/Denver ${BOARD_FREEBSD_MOUNTPOINT}/etc/localtime
}

7. ./crochet.sh -c config.sh
8. After compilation the image can be found in /root/crochet/work/Free*.img 