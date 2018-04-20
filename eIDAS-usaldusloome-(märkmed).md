[CEF eID pealeht](https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/eID)

CEF eID [töörühmad](https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/Join+a+closed+community+-+eID):
- eIDAS eID Implementation
- eIDAS Cooperation Network
- eIDAS Technical Subgroup
- eID Governance

[eIDAS määrus](http://eur-lex.europa.eu/legal-content/EN/TXT/?uri=uriserv:OJ.L_.2014.257.01.0073.01.ENG)

[Koostöövõrgustiku rakendusotsus](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32015D0296) - Komisjoni rakendusotsus (EL) 2015/296, 24. veebruar 2015, millega kehtestatakse menetluskord liikmesriikidevaheliseks koostööks e-identimise valdkonnas / Commission Implementing Decision (EU) 2015/296 of 24 February 2015 establishing procedural arrangements for cooperation between Member States on electronic identification

[Koostalitlusvõime raamistiku rakendusotsus](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32015R1501) - Komisjoni rakendusmäärus (EL) 2015/1501, 8. september 2015, koostalitlusvõime raamistiku kohta / Commission Implementing Regulation (EU) 2015/1501 of 8 September 2015 on the interoperability framework

[Usaldusnimekirjade rakendusotsus](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32015D1505) Komisjoni rakendusotsus (EL) 2015/1505, 8. september 2015, millega kehtestatakse usaldusnimekirjade tehnilised kirjeldused ja vormingud / Commission Implementing Decision (EU) 2015/1505 of 8 September 2015 laying down technical specifications and formats relating to trusted lists

[eIDAS rakendusaktide nimekiri](https://ec.europa.eu/futurium/en/content/eidas-implementing-acts)

[Trust configuration for eIDAS nodes](https://github.com/elegnamnden/eidas-trustconfig/blob/master/docs/eidas-trust-configuration.md)

What is the role of "national point of single contact"?

"The node operator shall communicate the metadata of the node management in a standardised machine processable manner and in a secure and trustworthy way." [(EU) 2015/1501](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32015R1501&from=EN), Art 9-1

Currently node operator publishes metadata at either 
/ConnectorMetadata and /ServiceMetadata endpoint, depending on type of node (Connector or Proxy Service) 

Node metadata contains claims that node operator itself can not made. First, that he is legal node operator.  
I have understood that National eIDAS Authority (NEA) decides who can be Node Operator - and legitimises Node Operator. How is this done currently? NEA tells 

Compare this to e-Delivery trust establishment mechanism. [](https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/PKI+Service
)


_Node operator_ "the entity responsible for ensuring that the node performs correctly and reliably its functions as a connection point." [(EU) 2015/1501](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32015R1501&from=EN), Art 2



_National point of single contact_ - "each Member State shall designate a point of single contact." [(EU) 2015/296](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32015D0296&from=EN). While implementation act does not detail, what are responsibilites of national point of single contact, it certainly is meant to be a national agency with authority to assure authenticy of node operator metadata. ("National eIDAS authority")

_Member State_ - represented by national eIDAS authority

_European Commission_ - represented by CEF

_Central Metadata Repository operator_

Node metadata of two types




