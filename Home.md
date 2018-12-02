Welcome to the BySpire wiki!

Here you can find resources, instructions and other related information to the project. 

***
## 1. How to setup the time-lapse imaging system using the raspberry pi and pi camera

To track the plant growth, we installed a simple imaging system using the raspberry pi on location at BySpire.

Parts List:We chose the pi zero because of its small size. If you have other pis, it should work the same way.

* [Raspberry Pi zero with wireless](https://thepihut.com/products/raspberry-pi-zero-w?variant=30333272081)
* [pi noir camera (i.e. without the ir filter so it is ir sensitive)](https://www.kjell.com/no/produkter/data-og-nettverk/raspberry-pi/raspberry-pi-pinoir-kameramodul-v2-p88054)
* [memory card](https://www.kjell.com/no/produkter/data-og-nettverk/datatilbehor/minnekort-lesere/minnekort/sandisk-ultra-micro-sd-kort-32-gb-p97601)
* [micro-usb charger](https://www.kjell.com/no/produkter/mobilt/mobiltelefonladere/samsung-lader/linocell-mobillader-med-micro-usb-kabel-1-a-p94905)

The following steps will setup the system and upload the images to a folder on google drive.
1. [Download and install raspbian](https://www.raspberrypi.org/downloads/raspbian/)
2. [Connect to your WiFi](https://www.raspberrypi.org/documentation/configuration/wireless/desktop.md)
3. open the command window and write `sudo apt-get update` and `sudo apt-get dist-upgrade`
4. Download gdrive binary for raspberry pi from here: https://github.com/prasmussen/gdrive to the pi home directory
5. open a pi terminal, first `chmod +x gdrive` then run ` ./gdrive about`
6. Copy the link given to the browser, and enter your google drive credentials, generate the key and copy back to the pi command window.
7. at the pi terminal, write `./gdrive mkdir timelapse`  (This creates the timelapse folder on your gdrive). The process generates a key to be used in the next step.
8. write `echo generated-key-from-making-timelapse-directory > parent` (this creates the parent file for uploading on the pi) 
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
  
# Check if we have the of the directory ID for today
if [ -f "/home/pi/$DATE" ]; then
  DIRECTORY_ID=$(</home/pi/$DATE)
  echo "found directory ID $DATE"

# No directory ID. Create new directory 
else
  echo "no daily directory found"
  DIRECTORY_ID=$(/home/pi/gdrive mkdir -p $PARENT_ID $DATE | awk {'print $2'})
  if [ -z $DIRECTORY_ID ]; then
    echo "gdrive directory creation failed"
    exit 1
  fi
  
  # Cache new directory ID as a file named by date
  echo $DIRECTORY_ID > /home/pi/$DATE
  echo "Created directory with ID $DIRECTORY_ID"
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
example: `*/5 7-20 * * * /home/pi/timelapse.sh ` (takes a picture every 5 min from 7 to 20, every day)
13. at pi terminal, create `/etc/cron.allow` add the default user pi

Now you are good to go!
The above procedure is mostly based on this [blog post](https://kylehase.blogspot.com/2017/03/updated-raspberry-pi-timelapse-camera.html) with minor bug fixes and some additional links.  