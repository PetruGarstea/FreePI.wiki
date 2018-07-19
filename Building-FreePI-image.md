```bash
1. pkg install git
2. git clone https://github.com/freebsd/crochet.git /root/crochet
3. pkg install u-boot-rpi2 rpi-firmware
4. svnlite checkout svn://svn.freebsd.org/base/head /usr/src
#svnlite checkout svn://svn.freebsd.org/base/releng/11.2/ /usr/src
5. cd /root/crochet

6. cat > config.sh

board_setup RaspberryPi2
option ImageSize 1950mb
option Growfs
option User ptg
option SwapFile 1024mb deferred
WORLDJOBS="8"
KERNJOBS="8"

8. Add desired options to your RPI2 kernel configuration
9. ./crochet.sh -c config.sh
10. After compilation the image can be found in /root/crochet/work/Free*.img 