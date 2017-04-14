**Vraag: Wat is het doel van de Exact proportie in het berichtenverkeer?**

Wij hebben deze geïmplementeerd vanuit GeoBgt en standaard op true gezet. Echter in de eerste aangeleverde testbestanden komt Exact helemaal niet voor. Wat wordt verwacht door BAG en wat wordt verzonden door BAG omtrent deze propertie? Is de waarde true (default) hetzelfde als niet meegeven?

**Antwoord: Met StUF:exact kan worden aangegeven dat alleen een gedeelte van de waarde overeen hoeft te stemmen.**

StUF:exact is een optioneel element om aan te geven of de waarde geheel of gedeeltelijk overeenstemt. In de StUF standaard staat o.a. :

> Bij een gelijk-selectie kan worden aangegeven dat alleen een gedeelte van de waarde overeen hoeft te stemmen. Dit > wordt gedaan door op een element binnen <gelijk> het attribute StUF:exact op te nemen met de waarde false. Wanneer het attribute StUF:exact ontbreekt of de waarde true heeft, dan voldoen alleen objecten, waarbij de waarde voor het selectiecriterium exact overeenkomt met de gespecificeerde waarde. Dit mechanisme is bijvoorbeeld nuttig, als je een persoon zoekt maar niet weet of hij Jansen heet of Janssen. Als voor het element binnen het element Jans en het attribute StUF:exact=”false” wordt gespecificeerd, dan worden zowel de Jansen’s als de Janssen’s teruggeven.

Voor Geo-BAG zal in het algemeen StUF:exact weggelaten kunnen worden (of als alternatief StUF:exact=true), tenzij er redenen zijn om aan te geven dat een bepaalde waarde gedeeltelijk overeenstemd. In dat laatste geval wordt StUF:exact=false opgenomen.

