```bash
1. pkg install poudriere
2. pkg install qemu-user-static
3. svn checkout https://svn0.us-east.FreeBSD.org/ports/head /usr/ports

4. binmiscctl add armv6 --interpreter "/usr/local/bin/qemu-arm-static" --magic "\x7f\x45\x4c\x46\x01\x01\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\x00\x28\x00" --mask  "\xff\xff\xff\xff\xff\xff\xff\x00\xff\xff\xff\xff\xff\xff\xff\xff\xfe\xff\xff\xff" --size 20 --set-enabled

5. poudriere jail -c -j 11armv632 -m svn+https -v head -a arm.armv6 -x
6. poudriere ports -c

7. cat > /usr/local/etc/poudriere.d/11armv632-pkglist

lang/python27
net/netcat
net/hping
net/hping-devel
net/proxychains-ng
net-mgmt/iftop
net-mgmt/ettercap
security/firewalk
security/nmap
sysutils/freecolor
sysutils/tmux
www/squid
www/squidclamav
www/squidguard
www/havp
sysutils/pftop

8. cat > /usr/local/etc/poudriere.d/11armv632-make.conf

WITHOUT_X11=yes

9. poudriere options -j 11armv632 -p default -f /usr/local/etc/poudriere.d/11armv632-pkglist
10. poudriere bulk -j 11armv632 -p default -f /usr/local/etc/poudriere.d/11armv632-pkglist
11. The packages are here /usr/local/poudriere/data/packages/11armv632-default/All
