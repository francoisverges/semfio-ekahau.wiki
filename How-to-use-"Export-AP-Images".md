_Friendly note: Use this script at your own risk. We will not be responsible for any lost data. We will recommend you to create a copy of your Ekahau project file before running the script against it._

## Script Description
The script extract all images part of the AP notes of an Ekahau Project file. It also renamed the picture file name using the name of the AP. 

The script will create a new directory called "AP-Images" where you execute the script. It organizes the pictures by floors. If multiple floors are available in the Ekahau project file, it will create 1 sub-directory per floor.

If multiple images are available under 1 AP object, the script will extract all these pictures, incrementing the name of the output image.

Example of the output:
* AP-Images
  * Floor 0
    * AP01.png
    * AP02.png
    * AP03.png
  * Floor 1
    * AP11.png
    * AP12.png
    * AP13.png
  * Floor 2
    * AP21-1.png
    * AP21-2.png
    * AP22-1.png
    * AP22-2.png
    * AP23-1.png
    * AP23-2.png

_Note: This script will work if you have multiple pictures within one note or multiple image notes attached to an AP._

## Support
This script has been tested for the following versions of Ekahau:
* Ekahau v10.0
* Ekahau v10.1
* Ekahau V10.2


## Download From macOS Terminal
Here is how to install the script to use it on your own machine:
`git clone https://github.com/francoisverges/semfio-ekahau.git`

Then you can navigate to the script directory:
`cd semfio-ekahau/export-AP-Images`


## Usage
You will need to run the script against an Ekahau project file (.esx project file).

In order to run the script, all you have to do is the following:
```python extract-AP-images.py ekahau_project.esx```

![Usage](https://www.cleartosend.net/wp-content/uploads/2020/06/ezgif.com-video-to-gif-3.gif)
![Output](https://www.cleartosend.net/wp-content/uploads/2020/06/ezgif.com-video-to-gif-4.gif)
