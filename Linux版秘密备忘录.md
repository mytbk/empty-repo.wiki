```
RFC: Request For Comments

常见问题
 
命令行连接IP网关？                     
      wget -Y off -T 10 -t 3 -O /dev/null --no-check-certificate
          "http://162.105.67.5/ipgw/ipgw.ipgw?uid=xxxxxxxx&
           password=xxxxxxxx&timeout=1&range=2&operation=connect"
      另外，operation可以改成disconnectall，表示断开所有连接;
            range改成1,表示连接收费地址。
      或，敬请版面搜索：ipgw

推荐的发行版
Debian: 老牌的Linux发行版，系统稳定，配置简单
Arch: 流行的社区发行版，跟进最新的技术
Gentoo: 具有强大定制性的发行版

各种安装源？
以下为常用的国内镜像源，后面接上你的发行版名称，
如fedora,ubuntu,debian,archlinux,...
http://mirrors.tuna.tsinghua.edu.cn/
http://mirror.bjtu.edu.cn/
http://mirrors.ustc.edu.cn/
http://mirrors.163.com/
http://mirrors.sohu.com/
ftp://ftp.sjtu.edu.cn/

      ubuntu      http://ubuntu.uestc.edu.cn/ubuntu
                  ftp://mirror.lzu.edu.cn/ubuntu
                  ftp://ftp.bupt.edu.cn/pub/mirror/ubuntu

      Fedora      ftp://ftp.bupt.edu.cn/pub/mirror/fedora

      Debian      http://ftp.cn.debian.org/debian
                  ftp://ftp.bupt.edu.cn/pub/mirror/debian


      另外推荐2个可以用ipv6的源
                  http://mirror.switch.ch/ftp/mirror/[发行版名]
                  http://ftp.heanet.ie/mirrors/  非常全面的一个镜像
      还有一个可以用ipv6的很多ftp站点的镜像
                  http://ftp.funet.fi/pub/mirrors/  

有没有啥Linux的入门书籍推荐?
slackbook  http://lcpu-master.mooo.com/file/documents/intro/slackbook-2.0.pdf
LFS  http://lcpu-master.mooo.com/file/documents/admin/misc/LFS/LFS-BOOK-7.5.pdf
Linux Command  http://lcpu-master.mooo.com/file/documents/admin/utils/The%20Linux%20Command%20Line.pdf
```