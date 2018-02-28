```xml
<?xml version="1.0" encoding="UTF-8"?>
<?oxygen RNGSchema="../../../theses.rng" type="xml"?>
<TEI xml:lang="fr" xmlns="http://www.tei-c.org/ns/1.0" xml:id="position-$id$">
<teiHeader>
    <fileDesc>
        <titleStmt>
            <title type="main">$titre$</title>      
            <author ref="https://www.idref.fr/$ref$">$author$</author>
        </titleStmt>
        <editionStmt>
            <edition>École nationale des chartes</edition>
        </editionStmt>
        <publicationStmt>
            <publisher>École nationale des chartes</publisher>
            <date when="2018"/>
            <availability status="restricted">
                <licence target="http://creativecommons.org/licenses/by-nc-nd/3.0/fr/"/>
            </availability>
        </publicationStmt>
        <seriesStmt>
                <title>Positions des thèses</title>  
                <idno type="issn">0755-2076</idno>
                <idno type="URI">http://www.sudoc.fr/013565311</idno>                
        </seriesStmt>
        <sourceDesc>
            <bibl>
                    <title>Positions des thèses soutenues par les élèves de la promotion de $promotion$ pour obtenir le diplôme d’archiviste paléographe</title> <pubPlace>Paris</pubPlace>,<publisher>École nationale des chartes</publisher><biblScope unit="annee">$promotion$</biblScope>
            <relatedItem type="these">
                <bibl>
                     <title ref="http://www.sudoc.fr/$ppnThese$">$titre$</title> 
                </bibl>
            </relatedItem>
            </bibl>     
        </sourceDesc>
    </fileDesc>
    <encodingDesc>
    <refsDecl n="CTS">
      <cRefPattern n="chapter"
        matchPattern="(\w+).(\w+)"
        replacementPattern="#xpath(/tei:TEI/tei:text/tei:body/tei:div[@n='$1']/tei:div[@n='$2'])">
        <p>This pointer pattern extracts part and chapter</p>
      </cRefPattern>
      <cRefPattern n="part"
        matchPattern="(\w+)"
        replacementPattern="#xpath(/tei:TEI/tei:text/tei:body/tei:div[@n='$1'])">
        <p>This pointer pattern extracts introduction, sources, part, conclusion and appendix</p>
      </cRefPattern>
    </refsDecl>
  </encodingDesc>
    <profileDesc>
        <langUsage>
            <language ident="fr"/>
        </langUsage>
    </profileDesc>
    <revisionDesc>
            <change who="Aurelia Vasile" when="2018-01-03">creation du template teiHeader</change>
            <change who="Sabine Roulleau" when="2018-01-29">ajout d'éléments au niveau du sourceDesc du template teiHeader</change>
            <change who="Ekaterina Batova" when="2018-02-03">creation d'arborescence des fichiers</change>
            <change who="Sybille Clochet" when="2018-02-10">creation du teiBody</change>
            <change who="Anastasiia Zadykhina" when="2018-02-10">ajout d'éléments au niveau du encodingdesc</change>
        </revisionDesc>
</teiHeader>
<text xml:lang="fre" xml:base="urn:cts:freLit:pos$promotion$.pos$id$.position-$id$">
    ```