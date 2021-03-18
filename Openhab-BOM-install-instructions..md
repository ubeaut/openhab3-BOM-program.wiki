Create an item of **string** type call it BOMdata (just so you can copy and paste later)

Go to this website to find your settings:
https://weather.bom.gov.au search for your location.

For example if you search for Brisbane you will see in the URL navigation area of your browser:
https://weather.bom.gov.au/location/r7hgdpk-brisbane-city

The part you need to add to the rule is just this bit: r7hgdpk

The the URL for the rule for Brisbane is:
https://api.weather.bom.gov.au/v1/locations/r7hgdpk/forecasts/daily

Then create a rule to go and get the data in json format:
You can run the rule whenever you want. Like twice a day?

The rule will be in the file contents of the project.

Run the get-icons.sh and this will download the icons from the BOM and rename the files that have dashes in them.
The script is not pretty but you only need to run it once.

After you have done all of the above you can create pages etc on the overview or other pages.
