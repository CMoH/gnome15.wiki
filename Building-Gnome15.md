# Building from source

```
sudo apt-get install autoconf libtool
autoreconf --install
./configure
```

If you get errors on missing packages, follow these steps:

`sudo apt-get install python-gtk2-dev python-virtkey python-pyinotify python-usb python-rsvg python-xlib python-gconf python-xdg python-lxml python-pil python-keyring`

then

```
git clone https://github.com/tuomasjjrasanen/python-uinput.git ~/Python-UInput
cd ~/Python-UInput
python setup.py build
sudo python setup.py install

```

finally

```
make
sudo make install
```
