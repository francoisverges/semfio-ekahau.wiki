_Friendly note: Use this script at your own risk. We will not be responsible for any lost data. We will recommend you to create a copy of your Ekahau project file before running the script against it.
Also, this script has not been tested at large._

## Script Description
This script will update the name of the AP model based on the name of the external antenna selected.

By default, the name of the model if not updated if you change the type of antenna used. This script aim to solve that small inconsistency.

## Support
This script has been tested for the following versions of Ekahau:
* Ekahau V10.2


## Download From macOS Terminal
Here is how to install the script to use it on your own machine:
`git clone https://github.com/francoisverges/semfio-ekahau.git`

Then you can navigate to the script directory:
`cd semfio-ekahau/update-ap-model-name`


## Usage
You will need to run the script against an Ekahau project file (.esx project file).

In order to run the script, all you have to do is the following:
```python update-ap-model-name.py ekahau_project.esx```

![Usage](https://www.cleartosend.net/wp-content/uploads/2020/07/Screen-Shot-2020-07-28-at-10.52.21-AM.png)


## Results
Here is what it will look like in Ekahau before running the script. As you can see the name of the antenna selected is not reflected in the name of the AP model.
![Before](https://www.cleartosend.net/wp-content/uploads/2020/07/Screen-Shot-2020-07-28-at-10.39.34-AM.png)


Here is what it will look like in Ekahau after running the script:
![After](https://www.cleartosend.net/wp-content/uploads/2020/07/Screen-Shot-2020-07-28-at-10.38.29-AM.png)