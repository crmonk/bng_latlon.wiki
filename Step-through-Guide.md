## Problem: 
Converting a CSV of BNG (UK OS Map Easting/Northing coordinates) into lat/lon coordinates accepted by the Google API. This was in the data migration stage.

## Inspecting/ Comparing Coordinates on map:
https://www.gridreferencefinder.com/

## Inspiration: 
http://www.hannahfry.co.uk/blog/2012/02/01/converting-british-national-grid-to-latitude-and-longitude-ii

## Installing Python Module using pip3: 
https://pypi.python.org/pypi/bng-latlon

    pip3 install bng-latlon

## Windows 10 - Python 3 Script for Converting Coordinates in CSV input file

	from bng_to_latlon import OSGB36toWGS84
	import csv

	#Read in from a file
	BNG = csv.reader(open('BNGcoordinates.csv', 'rU'), delimiter = ',')
	BNG.__next__() #Had to add the Underscores for Python 3 Interator method 'next', unlike Python 2

	#Get the output file ready
    #Issue encountered:
    #https://stackoverflow.com/questions/3348460/csv-file-written-with-python-has-blank-lines-between-each-row
    #Solution Option 1: In Python 3 you specify (newline='')
    #Solution Option 2: In Python 2 you need to open in binary mode ('wb+')

	outputFile = open('BNGandLatLon.csv', 'w+',newline='') 
	output=csv.writer(outputFile,delimiter=',')
	output.writerow(['Lat', 'Lon', 'E', 'N'])

	#Loop through the data
	for E,N in BNG:
		lat, lon = OSGB36toWGS84(float(E), float(N))
		output.writerow([str(lat), str(lon), str(E), str(N)])
	#Close the output file
	outputFile.close()