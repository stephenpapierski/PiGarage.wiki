# Install OS
1. Download Raspian Lite (Raspian Buster Lite version February 2020 at the time of writing this) [https://www.raspberrypi.org/downloads/raspbian/]
1. Install Raspian on the Pi [https://www.raspberrypi.org/documentation/installation/installing-images/README.md]
1. Enable SSH by placing a file named “ssh” (without any extension) onto the boot partition of the SD card
1. Insert SD card and network cable, then power the Pi
# Raspberry Pi Config
1. SSH to the Pi
ssh pi@raspberrypi (default password is “raspberry”)
1. Run configuration
sudo raspi-config
1. Optional: Change default password (Default passwords can be a security risk. If you’re worried about it, you should change it.)
    * Select “Change User Password
    * Enter new password
1. Optional: Change hostname (Set the visible name for this Pi on the network)
    * Select “Network Options”
    * Select “Hostname”
    * Enter new hostname (PiGarage)
1. Configure Wi-fi (unless you plan to run hardwired)
    * Select “Network Options”
    * Select “Wi-fi”
    * Select country
    * Enter SSID (Network name)
    * Enter network password
    * See [WiFi Setup](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) for more advanced wireless options.
1. Select “Finish”
1. Configure DHCP IP Reservation (process varies per router)
    * This will ensure the IP of the device doesn’t change, which would cause the Hubitat driver to lose connection with the device.
1. Reboot the Pi
    * sudo reboot
# Software Install
1. SSH to the Pi
    * ssh pi@PiGarage
1. Install dependencies
    * sudo apt update
    * sudo apt install git python3-pip
1. Install python packages
    * pip3 install RPi.GPIO flask
1. Install PiGarage
    * git clone https://github.com/stephenpapierski/PiGarage.git
1. Make PiGarage start when the Pi does
    * sudo cp PiGarage/raspi/pi-garage.service /etc/systemd/system/
    * sudo systemctl start pi-garage.service
    * sudo systemctl enable pi-garage.service