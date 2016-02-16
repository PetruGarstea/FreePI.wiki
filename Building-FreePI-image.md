```bash
1. git clone https://github.com/kientzle/crochet-freebsd.git /root/crochet
2. pkg install u-boot-rpi2
3. svnlite checkout https://svn0.us-west.freebsd.org/base/head /usr/src
4. cd /root/crochet

5. cat > config.sh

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

7. ./crochet.sh -c config.sh
8. After compilation the image can be found in /root/crochet/work/Free*.img 