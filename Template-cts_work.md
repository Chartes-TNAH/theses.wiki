```xml
<?xml version="1.0" encoding="UTF-8"?>
<ti:work xmlns:cpt="http://purl.org/capitains/ns/1.0#" xmlns:dc="http://purl.org/dc/elements/1.1/"
    xmlns:dct="http://purl.org/dc/terms/" xmlns:ti="http://chs.harvard.edu/xmlns/cts" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
    groupUrn="urn:cts:freLit:pos$promotion$" projid="freLit:pos$id$"
    urn="urn:cts:freLit:pos$promotion$.pos$id$" xml:lang="fre"> 
    <ti:title xml:lang="fre">$titre$</ti:title>
    <ti:edition workUrn="urn:cts:freLit:pos$promotion$.pos$id$" urn="urn:cts:freLit:pos$promotion$.pos$id$.position-$id$">
        <ti:label xml:lang="fre"><title type="main">$titre$</title></ti:label>
        <ti:description xml:lang="fre">
            <p>Positions des thèses soutenues par $author$ pour obtenir le diplôme d’archiviste paléographe</p>		
        </ti:description>
    </ti:edition>
    <cpt:structured-metadata>
        <dc:publisher xml:lang="fre">École nationale des Chartes</dc:publisher>
        <dc:date rdf:datatype="xsd:gYear">$promotion$</dc:date>
        <dct:isVersionOf xml:lang="fre">http://www.sudoc.fr/$ppnThese$</dct:isVersionOf> 
        <dc:creator xml:lang="fre">$author$</dc:creator>
        <dc:creator xml:lang="fre">https://www.idref.fr/$ref$</dc:creator>
    </cpt:structured-metadata>
</ti:work>
```