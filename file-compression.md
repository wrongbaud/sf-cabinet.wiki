# Notes on File Compression for EPOS Images

## Example File: ```shell.zgj```
First we run ```file``` and ```binwalk``` like good reverse engineers ...

```
pi@voidstar:~/projects/sf-cabinet/test-output/rootfs $ file shell.zgj
shell.zgj: data
pi@voidstar:~/projects/sf-cabinet/test-output/rootfs $ binwalk shell.zgj

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------

pi@voidstar:~/projects/sf-cabinet/test-output/rootfs $
```

Unfortunately that yields little - so let's focus on what we _do_ know from the minfs parsing script.

The metadata for the file is as follows:

```
INFO:root:Extracting file: b'shell.zgj'
Offset: 2560
Raw Size: 27976
origSize: 121372
Entry Length: 160
Flags: 6
Name Length: 9
Extra Length: 128
Name : b'shell.zgj'
```

It look like we have two size fields (I pulled these from an old minfs fuse driver and named them as they were named in the driver). And since the data has a relatively high entropy - we can probably assume that it's compressed. 

If we look at the first 0x20 bytes of the file we see the following:

```
pi@voidstar:~/projects/sf-cabinet/test-output/rootfs $ hexdump -n32 -C shell.zgj
00000000  5d 00 80 00 00 00 78 10  41 ae 90 01 08 ef c5 cb  |].....x.A.......|
00000010  ac d0 0e fb 70 31 69 ba  7c 2d ba e6 93 bf c4 51  |....p1i.|-.....Q|
```

The first byte sequence 0x5D is something that might stand out to some of you as it's a common sequence in an LZMA header. As a matter of fact, if we look a little deeper we can see this exact sequence [here](https://github.com/cscott/lzma-purejs/blob/master/FORMAT.md#lzma-file-format):

```
   -1   5d 00 00 01 00
   -2   5d 00 00 10 00
   -3   5d 00 00 08 00
   -4   5d 00 00 10 00
   -5   5d 00 00 20 00
   -6   5d 00 00 40 00
   -7  [5d 00 00 80 00] --- This is us!
   -8   5d 00 00 00 01
   -9   5d 00 00 00 02
``` 

According to the specification information [here](https://github.com/jljusten/LZMA-SDK/blob/master/DOC/lzma-specification.txt) the next 4 bytes after that sequence are _suppose_ to be the uncompressed size. Let's see what happens if we change the header of the binary to include the uncompressed size and try to extract it with 7zip


