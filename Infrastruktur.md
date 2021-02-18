# Infrastruktur

* Oberoende av molnleverantör så långt som möjligt
* Använd Docker som bas för implementation. Tre stycken containrar (Java, MySQL & Solr)
* Pipeline med Azure DevOps
* Miljöer i molnet: dev, test, prod. Dev & test skall ha begränsad access.
* Nätverksdesign skall kompletteras när vi väl börjar implementera 

Kommande steg
* Testa med att köra Spring Cloud mot specifik molnleverantör (Azure i första hand)
