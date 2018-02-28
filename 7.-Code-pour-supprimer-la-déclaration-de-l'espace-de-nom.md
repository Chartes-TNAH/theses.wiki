```py
import csv
with open ("url/theses.csv") as fichiercsv:
	reader=csv.DictReader(fichiercsv)
	for ligne in reader:
		if int(ligne["promotion"])>1999:
			with open("/url/theses/data/pos"+ligne["promotion"]+"/pos"+ligne["id"]+"/"+ligne["tri"]+".xml", "r")  as  infile, open("url/theses/data/pos"+ligne["promotion"]+"/pos"+ligne["id"]+"/"+ligne["tri"]+"2.xml", "w") as outfile:
				data = infile.read()
				data = data.replace(' xmlns="http://www.tei-c.org/ns/1.0"', '')
				outfile.write(data)
```