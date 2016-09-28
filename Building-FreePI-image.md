```bash
1. pkg install git
2. git clone https://github.com/kientzle/crochet-freebsd.git /root/crochet
3. pkg install u-boot-rpi2
4. svnlite checkout svn://svn.freebsd.org/base/head /usr/src
5. cd /root/crochet

6. cat > config.sh

board_setup RaspberryPi2
#board_setup VersatilePB
option ImageSize 1950mb
option Growfs
option User ptg
option SwapFile 1024mb deferred
WORLDJOBS="-j 8"
KERNJOBS="-j 8"

#customize_freebsd_partition () {
#}

8. Add desired options to your RPI2 kernel configuration

9. ./crochet.sh -c config.sh
10. After compilation the image can be found in /root/crochet/work/Free*.img 