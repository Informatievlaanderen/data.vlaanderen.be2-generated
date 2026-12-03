#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/vocabularium/notificatie/pieter/all-notificatie.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType Vocabulary --publicationEnvironment data.vlaanderen.be --language nl  

2026-12-03T08:42:56.616Z info: [JsonLdValidationService]: Loaded 62 URI prefixes into whitelist

2026-12-03T08:42:56.760Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/kadertBinnen for subject: [urn:oslo-toolchain:b4ca64e46bb0f8e4cadea3b59ddce5eb098a286776d746f00a44750bb6846629](all-notificatie.jsonld#L3111)

2026-12-03T08:42:56.761Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://schema.org/OpeningHoursSpecification for subject: [urn:oslo-toolchain:a63c1e6182fea455550c0089da9bc0a6684c5456038becbecd6dc57e6c3ae17a](all-notificatie.jsonld#L3555)

2026-12-03T08:42:56.762Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Deel vd kost verbonden aan de uitvoering van de Dienstverlening te betalen door de gebruiker.' for subject: [urn:oslo-toolchain:1e43c5927a52ccb703b499c0d5119ec4efb84e508dbb46f6f7d82345f20291a3](all-notificatie.jsonld#L3583), replace with 'van de'

2026-12-03T08:42:56.763Z warn: [JsonLdValidationService]: Found abbreviation 'EG' in sentence 'De overheids- en semioverheidsorganisaties die tot men zo tot de publieke sector kan rekenen worden in Europese richtlijn 2003/98/EG "openbaar lichaam" genoemd en gedefinieerd als: "de staat, zijn territoriale lichamen, publiekrechtelijke instellingen, en verenigingen gevormd door een of meer van deze lichamen of een of meer van deze publiekrechtelijke instellingen". En onder een publiekrechtelijke instelling verstaat men " iedere instelling die a) is opgericht met het specifieke doel te voorzien in behoeften van algemeen belang die niet van industriële of commerciële aard zijn, en b) rechtspersoonlijkheid heeft, en c) waarvan hetzij de activiteiten in hoofdzaak door de staat of zijn territoriale lichamen of andere publiekrechtelijke instellingen worden gefinancierd, hetzij het beheer is onderworpen aan toezicht door deze laatste, hetzij de leden van het bestuursorgaan, het leidinggevend orgaan of het toezichthoudend orgaan voor meer dan de helft door de staat, zijn territoriale lichamen of andere publiekrechtelijke instellingen zijn aangewezen.".

.' for subject: [[urn:oslo-toolchain:8246085000c5db3d2b03fae739aeca194c1bbdfede59a59c9a80e487e8eb9965](all-notificatie.jsonld#L3505)](all-notificatie.jsonld#L359), replace with 'bijvoorbeeld'

2026-12-03T08:42:56.768Z info: [JsonLdValidationService]: Validation found 2 non-whitelisted assigned URIs

2026-12-03T08:42:56.768Z info: [JsonLdValidationService]: Validation found 2 sentences with spelling mistakes or abbreviations.

2026-12-03T08:42:56.768Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-03T08:42:56.768Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-03T08:42:56.768Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/notificatie/pieter/all-notificatie.jsonld -o /tmp/reportlines  

