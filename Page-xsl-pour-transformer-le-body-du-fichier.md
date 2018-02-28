Voici ma page .xsl pour transformer le body des positions. Cette variante est un peu salle mais ça marche assez bien. Il y a quelques petits changements qui ne sont pas comptabilisés ici (p.ex. le mot "conclusion" dans l'attribut)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:tei="http://www.tei-c.org/ns/1.0" xmlns="http://www.tei-c.org/ns/1.0" exclude-result-prefixes="tei"  version="2.0">
    <xsl:output method="xml" indent="yes" omit-xml-declaration="yes"/>
    
    <xsl:template match="/">     
    
        <body>
            <xsl:element name="byline">
                <xsl:element name="docAuthor">
                    <xsl:copy-of select="//tei:forename"></xsl:copy-of>
                    <xsl:copy-of select="//tei:surname"></xsl:copy-of>
                </xsl:element>
            </xsl:element>
         <xsl:apply-templates select="//tei:front/tei:div"/>
            <xsl:for-each select="//tei:body/tei:div">
               <xsl:element name="div">
                   <xsl:attribute name="type">part</xsl:attribute>
                   <xsl:attribute name="n">
                       <xsl:value-of select="count(preceding::tei:div[parent::tei:front or parent::tei:body or parent::tei:back])+1"/>
                   </xsl:attribute>
                   <xsl:element name="head">
                       <xsl:value-of select="self::tei:div/tei:head/@n"/>
                       <xsl:text>.</xsl:text>
                       <xsl:element name="lb"/>
                       <xsl:value-of select="self::tei:div/tei:head"/>
                   </xsl:element>
                   <xsl:choose>
                       <xsl:when test="tei:div/self::tei:div">
                           <xsl:for-each select="tei:div/self::tei:div">
                               <xsl:call-template name="chapter"/>
                           </xsl:for-each>
                    </xsl:when>
                    <xsl:otherwise>
                        <xsl:copy-of select="self::tei:div/descendant-or-self::tei:p"/>
                   </xsl:otherwise>
                   </xsl:choose>
               </xsl:element>
           </xsl:for-each>
           <xsl:apply-templates select="//tei:back/tei:div"/>
        </body>
        <xsl:text disable-output-escaping="yes">&lt;/text&gt;</xsl:text> 
        <xsl:text disable-output-escaping="yes">&lt;/TEI&gt;</xsl:text> 
    </xsl:template>
    
    <xsl:template match="//tei:front/tei:div">
        <xsl:choose>
            <xsl:when test="self::tei:div/tei:head[not(contains(text(), 'Introduction'))]">
                <xsl:element name="div">
                    <xsl:attribute name="type">sources_et_historiography</xsl:attribute>
                    <xsl:attribute name="n">
                        <xsl:value-of select="count(preceding::tei:div[parent::tei:front or parent::tei:body or parent::tei:back])+1"/>
                    </xsl:attribute>
                    <xsl:copy-of select="self::tei:div/child::*"/>
                </xsl:element>
            </xsl:when>
            <xsl:otherwise>
                <xsl:element name="div">
                    <xsl:attribute name="type">introduction</xsl:attribute>
                    <xsl:attribute name="n">
                        <xsl:value-of select="count(preceding::tei:div[parent::tei:front or parent::tei:body or parent::tei:back])+1"/>
                    </xsl:attribute>
                    <xsl:copy-of select="self::tei:div/child::*"/>
                </xsl:element>
            </xsl:otherwise>
        </xsl:choose>    
    </xsl:template>  
    <xsl:template name="chapter">
        <xsl:element name="div">
            <xsl:attribute name="type">chapter</xsl:attribute>
            <xsl:attribute name="n">
                <xsl:value-of select="position()"/>
            </xsl:attribute>
            <xsl:element name="head">
                <xsl:value-of select="self::tei:div/tei:head/@*"/>
                <xsl:text>.</xsl:text>
                <xsl:element name="lb"/>
                <xsl:value-of select="self::tei:div/tei:head"/>
            </xsl:element>
            <xsl:copy-of select="self::tei:div/descendant-or-self::tei:p"/>
        </xsl:element>
    </xsl:template>
    <xsl:template match="//tei:back/tei:div">
        <xsl:choose>
            <xsl:when test="self::tei:div/tei:head[not(contains(text(), 'Conclusion'))]">
                <xsl:element name="div">
                    <xsl:attribute name="type">appendix</xsl:attribute>
                    <xsl:attribute name="n">
                        <xsl:value-of select="count(preceding::tei:div[parent::tei:front or parent::tei:body or parent::tei:back])+1"/>
                    </xsl:attribute>
                    <xsl:copy-of select="self::tei:div/child::*"/>
                </xsl:element>
            </xsl:when>
            <xsl:otherwise>
                <xsl:element name="div">
                    <xsl:attribute name="type">conclusion</xsl:attribute>
                    <xsl:attribute name="n">
                        <xsl:value-of select="count(preceding::tei:div[parent::tei:front or parent::tei:body or parent::tei:back])+1"/>
                    </xsl:attribute>
                    <xsl:copy-of select="self::tei:div/child::*"/>
                </xsl:element>
            </xsl:otherwise>
        </xsl:choose>      
    </xsl:template>
 </xsl:stylesheet>
```