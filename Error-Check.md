# sites

https://qiita.com/suzutsuki02c0/items/ff2fa6a98ae2b623b401  
https://www.xmisao.com/2013/12/28/linux-hdd-tips.html  

# Linux
## install
```shell
apt-get install smarttools
```

## usage
```shell
smartctl -a /dev/sda
```

### Error example
* I/O error
``` shell
$ dmesg -T
...(省略)...
[月  1月 13 04:05:52 2020] print_req_error: I/O error, dev sdb, sector 181900984
[月  1月 13 04:05:52 2020] EXT4-fs warning: 15 callbacks suppressed
[月  1月 13 04:05:52 2020] EXT4-fs warning (device sdb2): ext4_end_bio:323: I/O error 10 writing to inode 78372887 (offset 0 size 0 starting block 22737624)
[月  1月 13 04:05:52 2020] buffer_io_error: 79 callbacks suppressed
[月  1月 13 04:05:52 2020] Buffer I/O error on device sdb2, logical block 21424063
...(省略)...
```

* critical medium error
```shell
$ dmesg
...(省略)...
[ 2909.160643] sd 4:0:0:0: [sdc] UNKNOWN(0x2003) Result: hostbyte=0x00 driverbyte=0x08
[ 2909.160659] sd 4:0:0:0: [sdc] Sense Key : 0x3 [current]
[ 2909.160664] sd 4:0:0:0: [sdc] ASC=0x11 ASCQ=0x0
[ 2909.160670] sd 4:0:0:0: [sdc] CDB: opcode=0x28 28 00 38 a3 0c 20 00 00 20 00
[ 2909.160675] blk_update_request: critical medium error, dev sdc, sector 950209568
```

* readdir
```shell
$ dmesg
...(省略)...
[253651.861356] EXT2-fs (sdc1): error: ext2_check_page: bad entry in directory #7939: : directory entry across blocks - offset=84692, inode=42003, rec_len=5668, name_len=28
[253651.877830] EXT2-fs (sdc1): error: ext2_readdir: bad page in #7939
[253789.279076] EXT2-fs (sdc1): error: ext2_readdir: bad page in #7939
[340177.935191] EXT2-fs (sdc1): error: ext2_check_page: bad entry in directory #7939: : directory entry across blocks - offset=84692, inode=42003, rec_len=5668, name_len=28
[340177.951443] EXT2-fs (sdc1): error: ext2_readdir: bad page in #7939
```
