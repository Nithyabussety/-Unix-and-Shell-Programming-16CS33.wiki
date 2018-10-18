!Welcome to the -Unix-and-Shell-Programming-16CS33 wiki!
1. ****ulockmgr_server****:
              Filesystem  in  Userspace  (FUSE) is a simple interface for userspace programs to export a virtual filesystem to the Linux kernel. It also aims to provide a secure  method  for  non privileged users to create and mount their own filesystem implementation. ulockmgr_server is the Userspace Lock Manager Server for FUSE filesystems.

image:https://github.com/Nithyabussety/-Unix-and-Shell-Programming-16CS33/blob/master/IMG_20181011_231719.jpg

Output: ulockmgr_server is supported by libulockmgr.

ulo
2. ****unicode_start****:
            The unicode_start command will put the keyboard and console into Unicode (UTF-8) mode. 
            For the keyboard this means that one can attach 16-bit U+xxxx values to keyboard keys using loadkeys(1), and have these appear as UTF-8 input to user programs. Also, that one can type hexadecimal Alt-xxxx using the numeric keypad, and again produce UTF-8.
          For the console this means that the kernel expects UTF-8 output from user programs, and displays the output accordingly.

image:https://github.com/Nithyabussety/-Unix-and-Shell-Programming-16CS33/blob/master/IMG_20181012_152809.jpg

Output: The given input to the file is encoded into UTF-8 mode.