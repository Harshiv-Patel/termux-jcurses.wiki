Welcome to the termux-jcurses wiki!
## Building jcurses in termux : 
You'll need following packages:
* Clang or GCC
* JDK : 
Termux-packages does not have this package but openjdk-9 build will suffice as java part of jcurses is not very large. This armv7l build works for such small tasks : https://drive.google.com/folderview?id=0B8Q4yBRb9PSHQ2lfVVYzLU5JelE
Download proper package as per your CPU arch. These packages are not final release and should not be used for larger loads.
if you cannot get JDK working in your device, you can also build java part on a desktop.

The included Makefile has proper setup done for ARMv7l so running ".configure" script should not be done.
