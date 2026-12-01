#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20/all-leermiddelen.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment data.vlaanderen.be --language nl  

2026-12-01T10:42:15.091Z info: [JsonLdValidationService]: Loaded 62 URI prefixes into whitelist

2026-12-01T10:42:15.323Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Openingsuur vd plaats of dienst op de opgegeven dag vd week.' for subject: [urn:oslo-toolchain:ee9cfe0eea8860f9da792281e396feb6b875b51fcb29aa31a92c6019ebba8c0c](all-leermiddelen.jsonld#L1014), replace with 'van de'

2026-12-01T10:42:15.323Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Sluitingsuur vd plaats of dienst op de opgegeven dag vd week.' for subject: [urn:oslo-toolchain:7cc32b8548b857d89262475044d130b87584e7ec5b87119d13a3090b7756ec7f](all-leermiddelen.jsonld#L1052), replace with 'van de'

2026-12-01T10:42:15.323Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Einde ve Temporele Entiteit.' for subject: [urn:oslo-toolchain:24ceaa26c8f5a39467514e0a8c5346d967de499af9bc0835f75b72ab9a837095](all-leermiddelen.jsonld#L4016), replace with 'van een'

2026-12-01T10:42:15.323Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Start ve Temporele Entiteit.' for subject: [urn:oslo-toolchain:f00deba381b20c253aae271a68f767b26ac16fe05a8c484829216a73ea0a2ea8](all-leermiddelen.jsonld#L4066), replace with 'van een'

2026-12-01T10:42:15.324Z warn: [JsonLdValidationService]: Found abbreviation 'ttz' in sentence 'Temporele Entiteit waarvan de omvang en duurtijd verschilt van nul, ttz waarvoor de begin- en eindtijd verschillend zijn.' for subject: [urn:oslo-toolchain:5838fed78d504d5111f9cfddcb843288069e1de82ac7f96b28f25da68c11c439](all-leermiddelen.jsonld#L5513), replace with 'het is te zeggen'

2026-12-01T10:42:15.324Z warn: [JsonLdValidationService]: Found abbreviation 'dmv' in sentence 'Aanduiding van een geografische positie, dmv coördinaten, een toponiem, een adreslabel, een verwijzing naar een plaats/regio of verwijzing naar een adres.' for subject: [urn:oslo-toolchain:9da5e7aca6718868cfabb8f1ac7ddd152e0eabb4680401afc781139fd6e5c334](all-leermiddelen.jsonld#L5584), replace with 'door middel van'

2026-12-01T10:42:15.324Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Informatie over de openingsuren ve plaats of dienst.' for subject: [urn:oslo-toolchain:c35947b4ea05516bd3bdc5d373f83fca2365977e85d9c60794973d5a680a9f64](all-leermiddelen.jsonld#L5727), replace with 'van een'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Einde ve TemporeleEntiteit.' for subject: [urn:oslo-toolchain:24ceaa26c8f5a39467514e0a8c5346d967de499af9bc0835f75b72ab9a837095](all-leermiddelen.jsonld#L4016), replace with 'van een'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Start ve TemporeleEntiteit.' for subject: [urn:oslo-toolchain:f00deba381b20c253aae271a68f767b26ac16fe05a8c484829216a73ea0a2ea8](all-leermiddelen.jsonld#L4066), replace with 'van een'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 'ttz' in sentence 'TemporeleEntiteit waarvan de omvang en duurtijd verschilt van nul,ttz waarvoor de begin- en eindwaarde verschillend zijn.' for subject: [urn:oslo-toolchain:5838fed78d504d5111f9cfddcb843288069e1de82ac7f96b28f25da68c11c439](all-leermiddelen.jsonld#L5513), replace with 'het is te zeggen'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 'i.e' in sentence 'Deze definitie is een specificatie gebaseerd op de definitie van de kwaliteitsalliantie, i.e.: Het overkoepelende begrip voor zowel papieren als digitale producten, al dan niet in combinatie, ongeacht wie ze ontwikkelt: leraren, niet-commerciële en commerciële aanbieders.



Te substitueren door een meer specifiekere klasse van <a href="https://schema.org/CreativeWork">Schema.org CreativeWork</a>. Bijvoorbeeld: Book in het geval van een boek dat bestaat uit verschillende hoofdstukken.' for subject: [urn:oslo-toolchain:96029ebe2ff0152d81257f4b58c836fceefaffe6839163c604ff2cc19c70f6ec](all-leermiddelen.jsonld#L274), replace with 'Met andere woorden'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 'bvb' in sentence 'Te gebruiken ipv Concept als een voorgedefinieerde eenheid van QUDT beschikbaar is, bvb <a href="http://qudt.org/vocab/unit/M">meter</a>. Zie <a href="https://www.qudt.org/doc/DOC_VOCAB-UNITS.html">QUDT-units</a> voor meer info.' for subject: [urn:oslo-toolchain:f377d413ed884f0570c6e6ae53067fadb1adeb441386aa90c1c5661e5754b6cb](all-leermiddelen.jsonld#L454), replace with 'bijvoorbeeld'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 'bvb' in sentence 'Te gebruiken ipv Concept als een voorgedefinieerde eenheid van QUDT beschikbaar is, bvb <a href="http://qudt.org/vocab/currency/EUR">Euro</a>. Zie <a href="https://www.qudt.org/doc/DOC_VOCAB-UNITS-CURRENCY.html">QUDT-currency-units</a> voor meer info.' for subject: [urn:oslo-toolchain:861eae5937c38c3bfbd857302ac39707d9076a71664cdefa9ad2b269b8c4aae3](all-leermiddelen.jsonld#L496), replace with 'bijvoorbeeld'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 'Bvb' in sentence 'Bvb de naam van het gehucht waarin het adres ligt.' for subject: [urn:oslo-toolchain:950bdc15278fbf28ad7dfa7128e58c0f45db15d21133b289113a76ad53afab1a](all-leermiddelen.jsonld#L1383), replace with 'bijvoorbeeld'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 'tgv' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'ten gevolge van'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'van een'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'van de'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 'Bv' in sentence 'Bv de hoogte van een object,het gewicht,de temperatuur etc. Het gaat om een kenmerk dat numeriek uitgedrukt kan worden en in een bepaalde eenheid. Kwalitatieve aanduidingen zoals hoog,laag ed vallen hier dus niet onder.' for subject: [urn:oslo-toolchain:12c825c7add2ea0f85d15a7d0e02766bd19afd6233527563279f0d617cf707b2](all-leermiddelen.jsonld#L5554), replace with 'bijvoorbeeld'

2026-12-01T10:42:15.325Z warn: [JsonLdValidationService]: Found abbreviation 'ed' in sentence 'Bv de hoogte van een object,het gewicht,de temperatuur etc. Het gaat om een kenmerk dat numeriek uitgedrukt kan worden en in een bepaalde eenheid. Kwalitatieve aanduidingen zoals hoog,laag ed vallen hier dus niet onder.' for subject: [urn:oslo-toolchain:12c825c7add2ea0f85d15a7d0e02766bd19afd6233527563279f0d617cf707b2](all-leermiddelen.jsonld#L5554), replace with 'en dergelijke'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 'Bv' in sentence 'Bv als attribuut ve persoon of gebouw. De adresvoorstelling heeft niet enkel betrekking op Belgische adressen, ze kan gebruikt worden om buitenlandse adressen weer te geven (waar mogelijk andere adresaanduidingen dan huisnummer of busnummer worden gebruikt of waar adrescomponenten zoals adresgebieden voorkomen).' for subject: [urn:oslo-toolchain:bd900c543bebebfa5322af29daeb210033a7eb6448f8c9d523a53a2a0cf08286](all-leermiddelen.jsonld#L5614), replace with 'bijvoorbeeld'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Bv als attribuut ve persoon of gebouw. De adresvoorstelling heeft niet enkel betrekking op Belgische adressen, ze kan gebruikt worden om buitenlandse adressen weer te geven (waar mogelijk andere adresaanduidingen dan huisnummer of busnummer worden gebruikt of waar adrescomponenten zoals adresgebieden voorkomen).' for subject: [urn:oslo-toolchain:bd900c543bebebfa5322af29daeb210033a7eb6448f8c9d523a53a2a0cf08286](all-leermiddelen.jsonld#L5614), replace with 'van een'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 'i.e' in sentence 'Deze definitie is een specificatie gebaseerd op de definitie van de kwaliteitsalliantie, i.e.: Het overkoepelende begrip voor zowel papieren als digitale producten, al dan niet in combinatie, ongeacht wie ze ontwikkelt: leraren, niet-commerciële en commerciële aanbieders.' for subject: [urn:oslo-toolchain:d4537aa4da17463d4b613c0be4e4d9dae545259d00e88538a07875fbf0d73081](all-leermiddelen.jsonld#L5929), replace with 'Met andere woorden'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Typisch volgt de duur uit het opgeven ve begin- en eindtijdstip.' for subject: [urn:oslo-toolchain:a5d651436d0fe8163bcefe7524a003e2514cfc15c7ba4260ee4eff8722d340c3](all-leermiddelen.jsonld#L5995), replace with 'van een'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 'tbv' in sentence 'Specialisatie van Adresvoorstelling.locatieaanduiding tbv Belgische adressen.' for subject: [urn:oslo-toolchain:f47e3919f42284d624a62fd2c23212294b07d66280875feed1b0b7e4212f84dd](all-leermiddelen.jsonld#L1254), replace with 'ten behoeve van'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 'tgv' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'ten gevolge van'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'van een'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'van de'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 'tbv' in sentence 'Specialisatie van Adresvoorstelling:locatieaanduiding tbv Belgische adressen.' for subject: [urn:oslo-toolchain:8e87dc3685020ca4eed0c86a2b7e9911cf8cf5ca7d6625fcd8a31297aab082fa](all-leermiddelen.jsonld#L2097), replace with 'ten behoeve van'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 'Bv' in sentence 'Bv als attribuut ve persoon of gebouw. De adresvoorstelling heeft niet enkel betrekking op Belgische adressen, ze kan gebruikt worden om buitenlandse adressen weer te geven (waar mogelijk andere adresaanduidingen dan huisnummer of busnummer worden gebruikt of waar adrescomponenten zoals adresgebieden voorkomen).' for subject: [urn:oslo-toolchain:bd900c543bebebfa5322af29daeb210033a7eb6448f8c9d523a53a2a0cf08286](all-leermiddelen.jsonld#L5614), replace with 'bijvoorbeeld'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Bv als attribuut ve persoon of gebouw. De adresvoorstelling heeft niet enkel betrekking op Belgische adressen, ze kan gebruikt worden om buitenlandse adressen weer te geven (waar mogelijk andere adresaanduidingen dan huisnummer of busnummer worden gebruikt of waar adrescomponenten zoals adresgebieden voorkomen).' for subject: [urn:oslo-toolchain:bd900c543bebebfa5322af29daeb210033a7eb6448f8c9d523a53a2a0cf08286](all-leermiddelen.jsonld#L5614), replace with 'van een'

2026-12-01T10:42:15.326Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Typisch volgt de duur uit het opgeven ve begin- en eindtijdstip.' for subject: [urn:oslo-toolchain:a5d651436d0fe8163bcefe7524a003e2514cfc15c7ba4260ee4eff8722d340c3](all-leermiddelen.jsonld#L5995), replace with 'van een'

2026-12-01T10:42:15.331Z info: [JsonLdValidationService]: Validation successful! All assigned URIs are whitelisted.

2026-12-01T10:42:15.331Z info: [JsonLdValidationService]: Validation found 24 sentences with spelling mistakes or abbreviations.

2026-12-01T10:42:15.331Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-01T10:42:15.331Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-01T10:42:15.331Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20/all-leermiddelen.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment data.vlaanderen.be --language nl  

2026-12-01T10:42:16.193Z info: [JsonLdValidationService]: Loaded 62 URI prefixes into whitelist

2026-12-01T10:42:16.426Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Openingsuur vd plaats of dienst op de opgegeven dag vd week.' for subject: [urn:oslo-toolchain:ee9cfe0eea8860f9da792281e396feb6b875b51fcb29aa31a92c6019ebba8c0c](all-leermiddelen.jsonld#L1014), replace with 'van de'

2026-12-01T10:42:16.426Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Sluitingsuur vd plaats of dienst op de opgegeven dag vd week.' for subject: [urn:oslo-toolchain:7cc32b8548b857d89262475044d130b87584e7ec5b87119d13a3090b7756ec7f](all-leermiddelen.jsonld#L1052), replace with 'van de'

2026-12-01T10:42:16.427Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Einde ve Temporele Entiteit.' for subject: [urn:oslo-toolchain:24ceaa26c8f5a39467514e0a8c5346d967de499af9bc0835f75b72ab9a837095](all-leermiddelen.jsonld#L4016), replace with 'van een'

2026-12-01T10:42:16.427Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Start ve Temporele Entiteit.' for subject: [urn:oslo-toolchain:f00deba381b20c253aae271a68f767b26ac16fe05a8c484829216a73ea0a2ea8](all-leermiddelen.jsonld#L4066), replace with 'van een'

2026-12-01T10:42:16.428Z warn: [JsonLdValidationService]: Found abbreviation 'ttz' in sentence 'Temporele Entiteit waarvan de omvang en duurtijd verschilt van nul, ttz waarvoor de begin- en eindtijd verschillend zijn.' for subject: [urn:oslo-toolchain:5838fed78d504d5111f9cfddcb843288069e1de82ac7f96b28f25da68c11c439](all-leermiddelen.jsonld#L5513), replace with 'het is te zeggen'

2026-12-01T10:42:16.428Z warn: [JsonLdValidationService]: Found abbreviation 'dmv' in sentence 'Aanduiding van een geografische positie, dmv coördinaten, een toponiem, een adreslabel, een verwijzing naar een plaats/regio of verwijzing naar een adres.' for subject: [urn:oslo-toolchain:9da5e7aca6718868cfabb8f1ac7ddd152e0eabb4680401afc781139fd6e5c334](all-leermiddelen.jsonld#L5584), replace with 'door middel van'

2026-12-01T10:42:16.428Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Informatie over de openingsuren ve plaats of dienst.' for subject: [urn:oslo-toolchain:c35947b4ea05516bd3bdc5d373f83fca2365977e85d9c60794973d5a680a9f64](all-leermiddelen.jsonld#L5727), replace with 'van een'

2026-12-01T10:42:16.428Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Einde ve TemporeleEntiteit.' for subject: [urn:oslo-toolchain:24ceaa26c8f5a39467514e0a8c5346d967de499af9bc0835f75b72ab9a837095](all-leermiddelen.jsonld#L4016), replace with 'van een'

2026-12-01T10:42:16.428Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Start ve TemporeleEntiteit.' for subject: [urn:oslo-toolchain:f00deba381b20c253aae271a68f767b26ac16fe05a8c484829216a73ea0a2ea8](all-leermiddelen.jsonld#L4066), replace with 'van een'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 'ttz' in sentence 'TemporeleEntiteit waarvan de omvang en duurtijd verschilt van nul,ttz waarvoor de begin- en eindwaarde verschillend zijn.' for subject: [urn:oslo-toolchain:5838fed78d504d5111f9cfddcb843288069e1de82ac7f96b28f25da68c11c439](all-leermiddelen.jsonld#L5513), replace with 'het is te zeggen'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 'i.e' in sentence 'Deze definitie is een specificatie gebaseerd op de definitie van de kwaliteitsalliantie, i.e.: Het overkoepelende begrip voor zowel papieren als digitale producten, al dan niet in combinatie, ongeacht wie ze ontwikkelt: leraren, niet-commerciële en commerciële aanbieders.



Te substitueren door een meer specifiekere klasse van <a href="https://schema.org/CreativeWork">Schema.org CreativeWork</a>. Bijvoorbeeld: Book in het geval van een boek dat bestaat uit verschillende hoofdstukken.' for subject: [urn:oslo-toolchain:96029ebe2ff0152d81257f4b58c836fceefaffe6839163c604ff2cc19c70f6ec](all-leermiddelen.jsonld#L274), replace with 'Met andere woorden'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 'bvb' in sentence 'Te gebruiken ipv Concept als een voorgedefinieerde eenheid van QUDT beschikbaar is, bvb <a href="http://qudt.org/vocab/unit/M">meter</a>. Zie <a href="https://www.qudt.org/doc/DOC_VOCAB-UNITS.html">QUDT-units</a> voor meer info.' for subject: [urn:oslo-toolchain:f377d413ed884f0570c6e6ae53067fadb1adeb441386aa90c1c5661e5754b6cb](all-leermiddelen.jsonld#L454), replace with 'bijvoorbeeld'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 'bvb' in sentence 'Te gebruiken ipv Concept als een voorgedefinieerde eenheid van QUDT beschikbaar is, bvb <a href="http://qudt.org/vocab/currency/EUR">Euro</a>. Zie <a href="https://www.qudt.org/doc/DOC_VOCAB-UNITS-CURRENCY.html">QUDT-currency-units</a> voor meer info.' for subject: [urn:oslo-toolchain:861eae5937c38c3bfbd857302ac39707d9076a71664cdefa9ad2b269b8c4aae3](all-leermiddelen.jsonld#L496), replace with 'bijvoorbeeld'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 'Bvb' in sentence 'Bvb de naam van het gehucht waarin het adres ligt.' for subject: [urn:oslo-toolchain:950bdc15278fbf28ad7dfa7128e58c0f45db15d21133b289113a76ad53afab1a](all-leermiddelen.jsonld#L1383), replace with 'bijvoorbeeld'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 'tgv' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'ten gevolge van'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'van een'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'van de'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 'Bv' in sentence 'Bv de hoogte van een object,het gewicht,de temperatuur etc. Het gaat om een kenmerk dat numeriek uitgedrukt kan worden en in een bepaalde eenheid. Kwalitatieve aanduidingen zoals hoog,laag ed vallen hier dus niet onder.' for subject: [urn:oslo-toolchain:12c825c7add2ea0f85d15a7d0e02766bd19afd6233527563279f0d617cf707b2](all-leermiddelen.jsonld#L5554), replace with 'bijvoorbeeld'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 'ed' in sentence 'Bv de hoogte van een object,het gewicht,de temperatuur etc. Het gaat om een kenmerk dat numeriek uitgedrukt kan worden en in een bepaalde eenheid. Kwalitatieve aanduidingen zoals hoog,laag ed vallen hier dus niet onder.' for subject: [urn:oslo-toolchain:12c825c7add2ea0f85d15a7d0e02766bd19afd6233527563279f0d617cf707b2](all-leermiddelen.jsonld#L5554), replace with 'en dergelijke'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 'Bv' in sentence 'Bv als attribuut ve persoon of gebouw. De adresvoorstelling heeft niet enkel betrekking op Belgische adressen, ze kan gebruikt worden om buitenlandse adressen weer te geven (waar mogelijk andere adresaanduidingen dan huisnummer of busnummer worden gebruikt of waar adrescomponenten zoals adresgebieden voorkomen).' for subject: [urn:oslo-toolchain:bd900c543bebebfa5322af29daeb210033a7eb6448f8c9d523a53a2a0cf08286](all-leermiddelen.jsonld#L5614), replace with 'bijvoorbeeld'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Bv als attribuut ve persoon of gebouw. De adresvoorstelling heeft niet enkel betrekking op Belgische adressen, ze kan gebruikt worden om buitenlandse adressen weer te geven (waar mogelijk andere adresaanduidingen dan huisnummer of busnummer worden gebruikt of waar adrescomponenten zoals adresgebieden voorkomen).' for subject: [urn:oslo-toolchain:bd900c543bebebfa5322af29daeb210033a7eb6448f8c9d523a53a2a0cf08286](all-leermiddelen.jsonld#L5614), replace with 'van een'

2026-12-01T10:42:16.429Z warn: [JsonLdValidationService]: Found abbreviation 'i.e' in sentence 'Deze definitie is een specificatie gebaseerd op de definitie van de kwaliteitsalliantie, i.e.: Het overkoepelende begrip voor zowel papieren als digitale producten, al dan niet in combinatie, ongeacht wie ze ontwikkelt: leraren, niet-commerciële en commerciële aanbieders.' for subject: [urn:oslo-toolchain:d4537aa4da17463d4b613c0be4e4d9dae545259d00e88538a07875fbf0d73081](all-leermiddelen.jsonld#L5929), replace with 'Met andere woorden'

2026-12-01T10:42:16.430Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Typisch volgt de duur uit het opgeven ve begin- en eindtijdstip.' for subject: [urn:oslo-toolchain:a5d651436d0fe8163bcefe7524a003e2514cfc15c7ba4260ee4eff8722d340c3](all-leermiddelen.jsonld#L5995), replace with 'van een'

2026-12-01T10:42:16.430Z warn: [JsonLdValidationService]: Found abbreviation 'tbv' in sentence 'Specialisatie van Adresvoorstelling.locatieaanduiding tbv Belgische adressen.' for subject: [urn:oslo-toolchain:f47e3919f42284d624a62fd2c23212294b07d66280875feed1b0b7e4212f84dd](all-leermiddelen.jsonld#L1254), replace with 'ten behoeve van'

2026-12-01T10:42:16.430Z warn: [JsonLdValidationService]: Found abbreviation 'tgv' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'ten gevolge van'

2026-12-01T10:42:16.430Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'van een'

2026-12-01T10:42:16.430Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Vermijdt fouten tgv het opsplitsen ve adres in zijn onderdelen. Geeft de voorgeschreven volgorde vd verschillende onderdelen weer.' for subject: [urn:oslo-toolchain:38a2a965ba82440a8741ecb09f9af333d90d8bdbb47e015ce07cf10df4f1dcbf](all-leermiddelen.jsonld#L1849), replace with 'van de'

2026-12-01T10:42:16.430Z warn: [JsonLdValidationService]: Found abbreviation 'tbv' in sentence 'Specialisatie van Adresvoorstelling:locatieaanduiding tbv Belgische adressen.' for subject: [urn:oslo-toolchain:8e87dc3685020ca4eed0c86a2b7e9911cf8cf5ca7d6625fcd8a31297aab082fa](all-leermiddelen.jsonld#L2097), replace with 'ten behoeve van'

2026-12-01T10:42:16.430Z warn: [JsonLdValidationService]: Found abbreviation 'Bv' in sentence 'Bv als attribuut ve persoon of gebouw. De adresvoorstelling heeft niet enkel betrekking op Belgische adressen, ze kan gebruikt worden om buitenlandse adressen weer te geven (waar mogelijk andere adresaanduidingen dan huisnummer of busnummer worden gebruikt of waar adrescomponenten zoals adresgebieden voorkomen).' for subject: [urn:oslo-toolchain:bd900c543bebebfa5322af29daeb210033a7eb6448f8c9d523a53a2a0cf08286](all-leermiddelen.jsonld#L5614), replace with 'bijvoorbeeld'

2026-12-01T10:42:16.430Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Bv als attribuut ve persoon of gebouw. De adresvoorstelling heeft niet enkel betrekking op Belgische adressen, ze kan gebruikt worden om buitenlandse adressen weer te geven (waar mogelijk andere adresaanduidingen dan huisnummer of busnummer worden gebruikt of waar adrescomponenten zoals adresgebieden voorkomen).' for subject: [urn:oslo-toolchain:bd900c543bebebfa5322af29daeb210033a7eb6448f8c9d523a53a2a0cf08286](all-leermiddelen.jsonld#L5614), replace with 'van een'

2026-12-01T10:42:16.430Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Typisch volgt de duur uit het opgeven ve begin- en eindtijdstip.' for subject: [urn:oslo-toolchain:a5d651436d0fe8163bcefe7524a003e2514cfc15c7ba4260ee4eff8722d340c3](all-leermiddelen.jsonld#L5995), replace with 'van een'

2026-12-01T10:42:16.435Z info: [JsonLdValidationService]: Validation successful! All assigned URIs are whitelisted.

2026-12-01T10:42:16.435Z info: [JsonLdValidationService]: Validation found 24 sentences with spelling mistakes or abbreviations.

2026-12-01T10:42:16.435Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-01T10:42:16.435Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-01T10:42:16.435Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20/all-leermiddelen.jsonld -o /tmp/reportlines  

