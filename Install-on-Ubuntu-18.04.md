```sh
sudo apt install lirc -y
sudo nano /etc/lirc/lirc_options.conf
```
Change to following
```
driver          = default
device          = /dev/lirc0
```
```sh
sudo systemctl enable lircd.service && sudo systemctl start lircd.service
sudo systemctl status lircd.service
```