## How to setup the time-lapse imaging system using the raspberry pi and pi camera

To track the plant growth, we installed a simple imaging system using the raspberry pi on location at BySpire.

We chose the pi zero because of its small size. If you have other pis, it should work the same way.

Parts List:


* [Raspberry Pi zero with wireless](https://thepihut.com/products/raspberry-pi-zero-w?variant=30333272081)
* [pi noir camera (i.e. without the IR filter so it is IR sensitive)](https://www.kjell.com/no/produkter/data-og-nettverk/raspberry-pi/raspberry-pi-pinoir-kameramodul-v2-p88054)
* [memory card](https://www.kjell.com/no/produkter/data-og-nettverk/datatilbehor/minnekort-lesere/minnekort/sandisk-ultra-micro-sd-kort-32-gb-p97601)
* [micro-usb charger](https://www.kjell.com/no/produkter/mobilt/mobiltelefonladere/samsung-lader/linocell-mobillader-med-micro-usb-kabel-1-a-p94905)

The following steps will setup the system and upload the images to a folder on google drive.
1. [Download and install raspbian](https://www.raspberrypi.org/downloads/raspbian/) on the pi. 
2. [Connect to your WiFi](https://www.raspberrypi.org/documentation/configuration/wireless/desktop.md)
3. Enable VNC server on your pi at the pi configuration. This will allow you to remote access the pi later. Click on the VNC icon and open the connectivity dialogue. You can choose the cloud connection which let you access the pi from anywhere. This requires you to setup an VNC account. Go to [www.realvnc.com](www.realvnc.com) and complete the steps. Setup also a password for your user `pi`. You can then download the vnc viewer to your computer and access the pi directly from there. Note that in order to preview camera images over vnc, you need to right-click the vnc icon and go into `option`. Under `trouble shooting`, you need to click on `Enable experimental capture mode`. 

4. open a pi terminal window and write `sudo apt-get update` and `sudo apt-get dist-upgrade`
5. Download gdrive binary for raspberry pi from here: https://github.com/prasmussen/gdrive to the pi home directory
6. At the pi terminal first `chmod +x gdrive` then ` ./gdrive about`
7. Copy the link given to the browser, and enter your google drive credentials, generate the key and copy back to the pi command window.
8. at the pi terminal, write `./gdrive mkdir timelapse`  (This creates the timelapse folder on your gdrive). The process generates a key to be used in the next step.
9. write `echo generated-key-from-making-timelapse-directory > parent` (this creates the parent file for uploading on the pi) 
9. copy the following code to create the `timelapse.sh` file. Use settings described in [raspistill documentation ](https://www.raspberrypi.org/documentation/raspbian/applications/camera.md) to setup the correct parameters for the camera.

```#!/bin/bash
DATESTAMP=$(date +"%Y-%m-%dT%H%M%S")

# kill any running raspistill preview windows. See below
pkill raspistill

# Take photo
echo "taking photo $DATESTAMP.jpg"
raspistill -ISO 100 -ex auto -ev -10 -br 40 -co 20 -sa 10 -awb auto -ifx denoise -mm matrix -th none -o /tmp/$DATESTAMP.jpg

# upload photo
/home/pi/upload.sh $DATESTAMP.jpg
if [ $? -ne 0 ]; then
  # upload failed, move out of tmp to SD
  mv /tmp/$DATESTAMP.jpg /home/pi/Pictures/$DATESTAMP.jpg
  echo "Upload failed. Storing photo in ~./Pictures"
fi
```
10. copy the following code to create the `upload.sh` file
```#!/bin/bash
DATE=$(date +"%Y-%m-%d")
DATESTAMP=$(date +"%Y-%m-%dT%H%M%S")
YESTERDAY=$(date -d "yesterday 13:00" +"%Y-%m-%d")
PARENT_ID=$(</home/pi/parent)
SSID="<your SSID>"
# Cleanup
if [ -f "/home/pi/$YESTERDAY" ]; then
  rm /home/pi/$YESTERDAY
fi

# Check Internet
if ! ping -q -c 1 -W 5 google.com >/dev/null; then

  # Internet connection down.
  echo "404 internet not found. Trying to fix for next run..."

  # Try to refresh connection for next time
  sudo iw dev wlan0 disconnect
  sudo iw dev wlan0 connect $SSID
  sleep 20
  sudo ifdown --force wlan0
  sudo ifup wlan0
  exit 1
fi

# Check if an instance of gdrive is already running
if pgrep -x "gdrive" >/dev/null; then
  echo "another instance of gdrive is running. skipping upload"
  exit 1
fi
  
# Upload current photo if a photo was passed as an argument
if [ $# -eq 1 ]; then
  TEMPFILE="/tmp/$1"
  if [ -f $TEMPFILE ]; then
    /home/pi/gdrive upload --delete -p $PARENT_ID $TEMPFILE
    if [ $? -ne 0 ]; then
      echo "drive upload failed for $TEMPFILE"
      exit 1
    fi
  else
    # Photo file was passed as an argument but not found
    echo "passed photo was not found"
    exit 1
  fi
fi

# Upload any stored photos
for FILE in /home/pi/Pictures/*.jpg; do
  if [ -f $FILE ]; then
    /home/pi/gdrive upload --delete -p $PARENT_ID $FILE
    if [ $? -ne 0 ]; then
      echo "drive upload failed for $FILE"
      exit 1
    fi
  fi
done

exit 0
```
11. Use `raspistill -t 100000` to check the camera and focus. Use the little white cup that comes with the camera to turn the lens until it focuses at the distance you want.
12. at pi terminal, write `crontab -e` and set the interval using format as described [here](https://support.acquia.com/hc/en-us/articles/360004224494-Cron-time-string-format).
example: `*/5 7-20 * * * /home/pi/timelapse.sh ` (takes a picture every 5 min from 7 to 20, every day). Save and exit your chosen editor. 
13. At pi terminal, first write `cd /etc`. Then, `sudo nano cron.allow` and add user `pi` to the file.  

Now you are good to go!

**Reference:** The above procedure is mostly this [blog post](https://kylehase.blogspot.com/2017/03/updated-raspberry-pi-timelapse-camera.html) with some bug fixes and some additional links.  