_Friendly note: Use this script at your own risk. We will not be responsible for any lost data. We will recommend you to create a copy of your Ekahau project file before running the script against it._

## Script Description
This script auto populate the value of some tags based on the AP properties. We focused on the antenna(s) for this one which will auto-populate the value of the following tags:
* antenna-type
* antenna-vendor
* antenna-name

antenna-type would be set to "internal" or "external" depending on the type of antenna used.
antenna-vendor would be set to the antenna vendor (for external antenna only).
antenna-name would be set to the model of antenna (for external antenna only)

This script will only works if you create the tags within your project before running the script. The easier to do this is to create the three tags on an AP that has external antennas. The three tags to create are: "antenna-name", "antenna-type", and "antenna-vendor".

![Usage](https://www.cleartosend.net/wp-content/uploads/2020/07/Screen-Shot-2020-07-28-at-9.36.42-AM.png)


## Results
Here is what it will look like in Ekahau before running the script:
![Before](https://www.cleartosend.net/wp-content/uploads/2020/07/Screen-Shot-2020-07-28-at-9.32.58-AM.png)

Here is what it will look like in Ekahau after running the script:
![After](https://www.cleartosend.net/wp-content/uploads/2020/07/Screen-Shot-2020-07-28-at-9.11.20-AM.png)
![AP List View](https://www.cleartosend.net/wp-content/uploads/2020/07/Screen-Shot-2020-07-28-at-9.32.20-AM.png)
![AP Internal](https://www.cleartosend.net/wp-content/uploads/2020/07/Screen-Shot-2020-07-28-at-9.32.37-AM.png)


## Support
This script has been tested for the following versions of Ekahau:
* Ekahau V10.2+


## Download From macOS Terminal
Here is how to install the script to use it on your own machine:
`git clone https://github.com/francoisverges/semfio-ekahau.git`

Then you can navigate to the script directory:
`cd semfio-ekahau/tag-antenna`


## Usage
You will need to run the script against an Ekahau project file (.esx project file).

In order to run the script, all you have to do is the following:
```python tag-antenna.py ekahau_project.esx```

