Create an item of string type and call it BOMdata

Go to this website to find your settings:
https://weather.bom.gov.au

Below is an example for Brisbane.
Search for your location. In the browser address bar you will see something like this:

https://weather.bom.gov.au/location/r7hgdpk-brisbane-city

We want this bit of the URL: r7hgdpk 

The json url for Brisbane that will be used in the rule is:

https://api.weather.bom.gov.au/v1/locations/r7hgdpk/forecasts/daily

Then create a rule to go and get the data in json format:
You can run the rule whenever you want. Like twice a day?
The rule is in the files of the project.
Edit the rule and replace the location code that is in the rule with you code you have found from the previous steps.
Save the rule and run it. The item BOMdata should now have data in it.

Run the get-icons.sh and this will download the icons from the BOM and rename the files that have dashes in them. The script is not pretty but you only need to run it once.

Now you just have to add the parts you want to display on the overview page or other pages.
There are examples in the files of the project.

Hopefully you will end up with something like this:

![](https://github.com/ubeaut/openhab3-BOM-program/blob/main/forecast1.png)
![](https://github.com/ubeaut/openhab3-BOM-program/blob/main/forecast2.png)
![](https://github.com/ubeaut/openhab3-BOM-program/blob/main/forecast3.png)
![](https://github.com/ubeaut/openhab3-BOM-program/blob/main/forecast4.png)

The widget looks like this with the short text on right hand side:

![](https://github.com/ubeaut/openhab3-BOM-program/blob/main/widget.png)

This is the widget with the forecast temperatures on the right hand side. Not day 0 doesn't have a minimum as the day has started.

![](https://github.com/ubeaut/openhab3-BOM-program/blob/main/widget-temps.png)






