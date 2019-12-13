In the Quick Start guide it is explained how to launch the whole system. but what if you only wish to launch parts of it?
Well here is the guide for that!

1. start ros on the server with `roscore`
2. start the specific cameras you want with the script `startupb.sh metro0X` where metro0X corresponds to the ip or hostname configure in [here](https://github.com/DonHaul/Rvidere/blob/master/sysconfig.txt)).
3. `stopupb.sh metro0X` will stop that host 