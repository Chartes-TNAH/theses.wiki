``` py
def teiHeader (templateTei="/url/teiHeader_template.xml", fichierCSV="/url/theses/theses.csv"):
  with open (templateTei) as fichier:
    template=fichier.read()
  import csv
  with open (fichierCSV) as fichier:
    reader=csv.DictReader(fichier)   
    for ligne in reader:
      if int(ligne["promotion"])>1999:
        fichierAuteur=template.replace("$titre$", ligne["titre"]).replace("$ref$", ligne["authorRef"]).replace("$author$", ligne["prenom"]+" "+ligne["nom"]).replace("$promotion$", ligne["promotion"]).replace("$ppnThese$", ligne["ppn_these"])
        with open ('url/theses/data/pos'+ligne["promotion"]+'/pos'+ligne["id"]+"/"+ligne["nom"]+"_teiHeader"+'.xml', 'w') as teiComplet:  
          teiComplet.write(fichierAuteur)
teiHeader() 
```