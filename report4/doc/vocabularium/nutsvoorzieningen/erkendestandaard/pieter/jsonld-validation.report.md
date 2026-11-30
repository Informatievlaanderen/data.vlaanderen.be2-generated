#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/vocabularium/nutsvoorzieningen/erkendestandaard/pieter/all-nutsvoorzieningen.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType Vocabulary --publicationEnvironment data.vlaanderen.be --language nl  

2026-11-30T15:16:14.401Z info: [JsonLdValidationService]: Loaded 62 URI prefixes into whitelist

2026-11-30T15:16:15.221Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://def.isotc211.org/iso19157/2013/DataQuality_2#DQ_PositionalAccuracy for subject: [[urn:oslo-toolchain:44843844d55ab0d1ed8d6a41c4d74582512ae20d701c648ff35e0eb5dbdd761e](all-nutsvoorzieningen.jsonld#L17645)](all-nutsvoorzieningen.jsonld#L1105)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://def.isotc211.org/iso19157/2013/DataQuality_2#DQ_Element for subject: [urn:oslo-toolchain:8fb6ba1d3f7dc93d454142e3d6c51cd9186603c459b325117121b317d016e0ff](all-nutsvoorzieningen.jsonld#L17649)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://def.isotc211.org/iso19103/2015/MeasureTypes#UnitOfMeasure for subject: [urn:oslo-toolchain:354c960634342862b70ac44d91762896a16260b6fcd67cd6f9dec6d336c2d004](all-nutsvoorzieningen.jsonld#L3981)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://def.isotc211.org/iso19103/2015/MeasureTypes#UomLength for subject: [urn:oslo-toolchain:06417d7a42222edc10045142aaa9424e23abce85195c5c09a9b72631be337506](all-nutsvoorzieningen.jsonld#L4093)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://def.isotc211.org/iso19103/2015/MeasureTypes#UnitOfMeasure.uomIdentifier for subject: [urn:oslo-toolchain:cb57d259d6070634f30ffaf2d6685ac45836372a8633a0ad2cf0448df437eb40](all-nutsvoorzieningen.jsonld#L7027)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://def.isotc211.org/iso19103/2015/MeasureTypes#Measure.value for subject: [urn:oslo-toolchain:22948954f1dd4527b25c2ac8945d3d607f41d886a9e8a77c2e154dbf25511db0](all-nutsvoorzieningen.jsonld#L10448)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://def.isotc211.org/iso19103/2015/MeasureTypes#Measure.uom for subject: [urn:oslo-toolchain:c20a4e04ab4d044d87b004fcaa559c4d9fe784a4551e73aa70b3527bd75a2e01](all-nutsvoorzieningen.jsonld#L10514)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/activiteit for subject: [urn:oslo-toolchain:ef62eddb3ff031d62edee717bf32bd0026562c33b01494a60d6d3869ba403980](all-nutsvoorzieningen.jsonld#L11138)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/input for subject: [urn:oslo-toolchain:3d0a1f60e96be6b813b64f3b278a857a7ecb9386393f0fe5e2816d7584200eff](all-nutsvoorzieningen.jsonld#L11228)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/output for subject: [urn:oslo-toolchain:88e19f4c2a1a3ec7d1824a85d2a11a3596a98e78c943e37985df8714534bf160](all-nutsvoorzieningen.jsonld#L11302)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://def.isotc211.org/iso19103/2015/MeasureTypes#Length.uom for subject: [urn:oslo-toolchain:82266d7cc586032b2b32bdfbce51424a0bfc5b462cde9e09aa0ea8b55d1ebbcb](all-nutsvoorzieningen.jsonld#L13718)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://def.isotc211.org/iso19103/2015/MeasureTypes#Measure for subject: [urn:oslo-toolchain:743922133d68394af436515f2fa1588dfa70382d9107d0dd831f5bef503b0830](all-nutsvoorzieningen.jsonld#L16599)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://def.isotc211.org/iso19103/2015/MeasureTypes#Length for subject: [urn:oslo-toolchain:88bce17a15a3d15f384266d1b1eaae43d5dda95179e9682053f1566972724c3e](all-nutsvoorzieningen.jsonld#L16661)

2026-11-30T15:16:15.222Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/Adres for subject: [urn:oslo-toolchain:01106fefaa59eb9a01e5ec39fbdc94f19a00425ad8913d481961897de55756a7](all-nutsvoorzieningen.jsonld#L17734)

2026-11-30T15:16:15.232Z warn: [JsonLdValidationService]: Found abbreviation 'Bvb' in sentence 'Bvb als het object een Pijp is: een Pijp kan Kabels omvatten of andere Pijpen. Analoog voor leidingen vh type Kanaal. Kabels zijn geen KabelEnLeidingContainers. OPMERKING: of de KabelOfLeidingContainer uiteindelijk andere elementen bevat wordt weergegeven door de uitgaande relaties naar die andere relaties (bvb Kanaal.pijp, Pijp.kabel, Kanaal.kabel, Pijp.pijp etc).' for subject: [urn:oslo-toolchain:ac23a3b470cea673d67b84f859b95c093a29e19d3a2cff969ddb510c7979c46b](all-nutsvoorzieningen.jsonld#L17532), replace with 'bijvoorbeeld'

2026-11-30T15:16:15.232Z warn: [JsonLdValidationService]: Found abbreviation 'vh' in sentence 'Bvb als het object een Pijp is: een Pijp kan Kabels omvatten of andere Pijpen. Analoog voor leidingen vh type Kanaal. Kabels zijn geen KabelEnLeidingContainers. OPMERKING: of de KabelOfLeidingContainer uiteindelijk andere elementen bevat wordt weergegeven door de uitgaande relaties naar die andere relaties (bvb Kanaal.pijp, Pijp.kabel, Kanaal.kabel, Pijp.pijp etc).' for subject: [urn:oslo-toolchain:ac23a3b470cea673d67b84f859b95c093a29e19d3a2cff969ddb510c7979c46b](all-nutsvoorzieningen.jsonld#L17532), replace with 'van het'

2026-11-30T15:16:15.232Z warn: [JsonLdValidationService]: Found abbreviation 'bv' in sentence 'De definitie heeft betrekking op Belgische adressen. In andere landen kan een adres eventueel verwijzen naar andere geografisch objecten (niet gebouweenheid of perceel) of bestaan uit andere aanduidingen (verschillend van huisnummer en busnummer) of uit andere componenten dan straatnaam, gemeentenaam of postcode. Alternatieve adresaanduidingen dan huisnummer of busnummer (bv ingangaanduiding, trapaanduiding, verdiepaanduiding...) of een gebouwnaam of kamernaam ed zijn mogelijk dmv een associatie met adresuitbreiding. Uitwisseling van buitenlandse adressen moet gebeuren mbv het object adresvoorstelling.' for subject: [urn:oslo-toolchain:01106fefaa59eb9a01e5ec39fbdc94f19a00425ad8913d481961897de55756a7](all-nutsvoorzieningen.jsonld#L17734), replace with 'bijvoorbeeld'

2026-11-30T15:16:15.232Z warn: [JsonLdValidationService]: Found abbreviation 'ed' in sentence 'De definitie heeft betrekking op Belgische adressen. In andere landen kan een adres eventueel verwijzen naar andere geografisch objecten (niet gebouweenheid of perceel) of bestaan uit andere aanduidingen (verschillend van huisnummer en busnummer) of uit andere componenten dan straatnaam, gemeentenaam of postcode. Alternatieve adresaanduidingen dan huisnummer of busnummer (bv ingangaanduiding, trapaanduiding, verdiepaanduiding...) of een gebouwnaam of kamernaam ed zijn mogelijk dmv een associatie met adresuitbreiding. Uitwisseling van buitenlandse adressen moet gebeuren mbv het object adresvoorstelling.' for subject: [urn:oslo-toolchain:01106fefaa59eb9a01e5ec39fbdc94f19a00425ad8913d481961897de55756a7](all-nutsvoorzieningen.jsonld#L17734), replace with 'en dergelijke'

2026-11-30T15:16:15.232Z warn: [JsonLdValidationService]: Found abbreviation 'dmv' in sentence 'De definitie heeft betrekking op Belgische adressen. In andere landen kan een adres eventueel verwijzen naar andere geografisch objecten (niet gebouweenheid of perceel) of bestaan uit andere aanduidingen (verschillend van huisnummer en busnummer) of uit andere componenten dan straatnaam, gemeentenaam of postcode. Alternatieve adresaanduidingen dan huisnummer of busnummer (bv ingangaanduiding, trapaanduiding, verdiepaanduiding...) of een gebouwnaam of kamernaam ed zijn mogelijk dmv een associatie met adresuitbreiding. Uitwisseling van buitenlandse adressen moet gebeuren mbv het object adresvoorstelling.' for subject: [urn:oslo-toolchain:01106fefaa59eb9a01e5ec39fbdc94f19a00425ad8913d481961897de55756a7](all-nutsvoorzieningen.jsonld#L17734), replace with 'door middel van'

2026-11-30T15:16:15.232Z warn: [JsonLdValidationService]: Found abbreviation 'mbv' in sentence 'De definitie heeft betrekking op Belgische adressen. In andere landen kan een adres eventueel verwijzen naar andere geografisch objecten (niet gebouweenheid of perceel) of bestaan uit andere aanduidingen (verschillend van huisnummer en busnummer) of uit andere componenten dan straatnaam, gemeentenaam of postcode. Alternatieve adresaanduidingen dan huisnummer of busnummer (bv ingangaanduiding, trapaanduiding, verdiepaanduiding...) of een gebouwnaam of kamernaam ed zijn mogelijk dmv een associatie met adresuitbreiding. Uitwisseling van buitenlandse adressen moet gebeuren mbv het object adresvoorstelling.' for subject: [urn:oslo-toolchain:01106fefaa59eb9a01e5ec39fbdc94f19a00425ad8913d481961897de55756a7](all-nutsvoorzieningen.jsonld#L17734), replace with 'met behulp van'

2026-11-30T15:16:15.233Z warn: [JsonLdValidationService]: Found abbreviation 'Bvb' in sentence 'Bvb als het object een Pijp is: een Pijp kan Kabels omvatten of andere Pijpen. Analoog voor leidingen vh type Kanaal. Kabels zijn geen KabelEnLeidingContainers. OPMERKING: of de KabelOfLeidingContainer uiteindelijk andere elementen bevat wortdt weergegeven door de uitgaande relaties naar die andere relaties (bvb Kanaal.pijp, Pijp.kabel, Kanaal.kabel, Pijp.pijp etc).' for subject: [urn:oslo-toolchain:ac23a3b470cea673d67b84f859b95c093a29e19d3a2cff969ddb510c7979c46b](all-nutsvoorzieningen.jsonld#L17532), replace with 'bijvoorbeeld'

2026-11-30T15:16:15.233Z warn: [JsonLdValidationService]: Found abbreviation 'vh' in sentence 'Bvb als het object een Pijp is: een Pijp kan Kabels omvatten of andere Pijpen. Analoog voor leidingen vh type Kanaal. Kabels zijn geen KabelEnLeidingContainers. OPMERKING: of de KabelOfLeidingContainer uiteindelijk andere elementen bevat wortdt weergegeven door de uitgaande relaties naar die andere relaties (bvb Kanaal.pijp, Pijp.kabel, Kanaal.kabel, Pijp.pijp etc).' for subject: [urn:oslo-toolchain:ac23a3b470cea673d67b84f859b95c093a29e19d3a2cff969ddb510c7979c46b](all-nutsvoorzieningen.jsonld#L17532), replace with 'van het'

2026-11-30T15:16:15.233Z warn: [JsonLdValidationService]: Found abbreviation 'bv' in sentence 'De reden waarom de Netwerkelementen bij elkaar gebracht worden in een Netwerk kan verschillen, bv omdat ze geschikt zijn voor een bepaald type vervoermiddel.' for subject: [urn:oslo-toolchain:c1d410c9eae916510378d93dfcf91dc6be73b2b0d6e29923ab5c289baa397394](all-nutsvoorzieningen.jsonld#L17682), replace with 'bijvoorbeeld'

2026-11-30T15:16:15.242Z info: [JsonLdValidationService]: Validation found 14 non-whitelisted assigned URIs

2026-11-30T15:16:15.242Z info: [JsonLdValidationService]: Validation found 4 sentences with spelling mistakes or abbreviations.

2026-11-30T15:16:15.242Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-11-30T15:16:15.242Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-11-30T15:16:15.242Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/nutsvoorzieningen/erkendestandaard/pieter/all-nutsvoorzieningen.jsonld -o /tmp/reportlines  

