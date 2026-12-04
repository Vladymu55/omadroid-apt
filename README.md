# omadroid-apt

Binary apt repository for the `dev.omadroid` Android app (an aarch64, Termux-based userland with
prefix `/data/data/dev.omadroid/files/usr`). The packages are built automatically from Termux's
open-source package recipes, with the package name changed. They do not work in Termux itself.

Upstream source: https://github.com/termux/termux-packages

apt source line inside the app:

    deb https://vladymu55.github.io/omadroid-apt/ stable main
