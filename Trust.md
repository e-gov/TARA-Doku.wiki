What is the role of "national point of single contact"?

> "The node operator shall communicate the metadata of the node management in a standardised machine processable manner and in a secure and trustworthy way." [(EU) 2015/1501](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32015R1501&from=EN), Art 9-1

There are things that node operator can say and things that he can not. He can advertise his cryptocapabilities, but he himself can not declare himself node operator, declare his public/private attribute and choose type of his node (proxy or connector).  

Only national eIDAS authority can say who is legitimate node operator. (In closer look, situation is different for proxy service and connector service nodes. National eIDAS authority also must have a procedure to revoke a node operator from his status.

We can envisage a system, resembling CEF eDelivery PKI Service [1], where:
- each national eIDAS authority has account
- and using secure web browser interface, enters metadata about nodes:
  - node operator name
  - node metadata URL
  - node country
  - node name (if different from node URL)
  - node type (proxy or connector)
  - node sector (public, private, mixed(?))
  - node metadata signature certificate (public key in X.509 format)

The system can be named eIDAS Trust Central or like that (many names possible). We use provisory name "Trust Central (TC)" here (finding the best name is not focus here). Trust Central has to be governed by strict rules and procedures - these are best established by Member States). Management Board with equal representation of Member States. Charter. Trust Central can be operated by a public or even private body, under contract with Management Board. (Compare with CEF eDelivery PKI Service, where EC has contracted private companies to provide technical certification services).

Node that the data set gathered in "Trust Central" is not complete metadata about nodes. Node operators still publish metada, according to SAML protocol. Data gathered in "Trust Central" is minimal data required to establish trust in expanding eIDAS network. 

"Trust Central" compiles a daily machine-readable list of aforementioned trust data ("Trust Data") and makes it publicly available.
(Alternative: makes it available only to node operators and national eIDAS authorities).

Node operators use "Trust Data" as follows:

Connector service operator discovers from "Trust Data" available proxy services and their essential characteristics (.
For detailed metadata, operator makes a SAML request to proxy service metadata URL, and verifies received metadata signature against certificate from "Trust Data".

Proxy service operator uses "Trust Central" to verify legitimacy and authenticity of incoming authentication requests.   

- - -

Remarks. 

(1) eIDAS law speaks about "Member States", not "national eIDAS authorities". There is the legal term "national point of single contact"

> "each Member State shall designate a point of single contact." [(EU) 2015/296](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32015D0296&from=EN).

Implementation act 2015/296 does not detail responsibilities of national point of single contact. In practice, however, it certainly is meant to be a national agency with single authority define who is node operator. ("National eIDAS authority")

Compare this to eDelivery model, where there are many "domain network" and no single national authority. (Instead, "domain networks" are governed by EC directorates).

(2) Current eIDAS trust establishment procedures - and these are spelled out on abstract level only - and partly mismatch with current software (1.4) - which has been unsufficiently documented as well - perhaps do not separate clearly national eIDAS authority and node operator roles. Understandably, in many cases national eIDAS authority itself is operator of node.

(3) However, slamming proxy and connector services into one node software installation is questionable. Gains from common components may not outweigh more complex configuration.

(4) There is no convincing, generally applicable justification for the "1 connector per country" model. Meant to protect proxy service operators from help requests. Meant to solve the trust problem. Meant to protect national e-services from SAML protocol. However, there must be a secure protocol anyway to connect national e-services to national connector. SAML SSO is not that much different from OpenID Connect from implementation effort point of view. Therefore, if a mechanised solution to trust problem become available, there is no need for middleman.

(5) Compare this to evolution of eDelivery. When it started, in 2013, in e-SENS project, all participating countries, except Estonia, saw the "4-corner model" as the appropriate of cross-border public sector data exchange. (4-corner means a single concentrator node per country). However, very soon it evolved to a view that each ministry could have a e-Delivery node. Then, a view emerged that private entities too. This means 10,000s of nodes.

(6) Our experience in operating similar networks (X-Road, national document exchange layer) is that a national authority as we are should limit its role to definition of technical protocols and minimal set trust establishment activities. 
We are willing to operate as a "Registration Authority". This involves admitting entities to network. Certification Authority function is outsourced to a joint venture of banks and telecoms. We do not want actual data traffic go through our systems. In this respect, multiplication of connectors is a good trend.

(7) If CEF developed connector sofware could be made so simple, that e-service operators could integrate it directly, then the need for intra-country protocol disappears. However, this would means 100s or 1000s of connector nodes - and a mechanised trust management solution.
 
(8) Some PKI and trust management expert was written that every tenfold increase in number of parties necessitates a completely different trust architecture. This supports the proposal. 

[1] [CEF PKI Service](https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/PKI+Service
)
