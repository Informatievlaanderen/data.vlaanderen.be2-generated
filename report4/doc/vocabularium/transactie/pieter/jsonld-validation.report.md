#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/vocabularium/transactie/pieter/all-transactie.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType Vocabulary --publicationEnvironment data.vlaanderen.be --language nl  

2026-12-15T07:52:44.256Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-15T07:52:44.477Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://lod.milieuinfo.be/ns/dossier for subject: [urn:oslo-toolchain:9e5e0c767f5217007a01e9bda12791b3efcbb7039bfb8644a83b1f10ad7e0d8e](all-transactie.jsonld#L647)

2026-12-15T07:52:44.477Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/consument for subject: [urn:oslo-toolchain:4ccb5b24b4247a1e321720f81e5570679772601eb8f86ca473454a4bc95d474f](all-transactie.jsonld#L3627)

2026-12-15T07:52:44.477Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/participant for subject: [urn:oslo-toolchain:cd24bab5816b29b8ef7c3107cd592d6b2218b3f2ed5c104f99d4911787b48350](all-transactie.jsonld#L3733)

2026-12-15T07:52:44.477Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/Participatie.PubliekeDienstverlening%20(consumptie) for subject: [urn:oslo-toolchain:5f641e0c8bd27b0476efd9cdb893d2c55165be3e673376f26f466367afb190c4](all-transactie.jsonld#L3759)

2026-12-15T07:52:44.477Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/Participatie.Agent for subject: [urn:oslo-toolchain:1dba2ceab2a9b9b989bbc9e5ed146f1dd59e08117212544d969a0fd33d403c14](all-transactie.jsonld#L3785)

2026-12-15T07:52:44.477Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://schema.org/ContactPoint for subject: [urn:oslo-toolchain:cc306064b934934951b9d90f754dc4b7697b301be72fcb05323c1f8282978c60](all-transactie.jsonld#L4457)

2026-12-15T07:52:44.480Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Positie binnen een Organisatie, kan bestaan los vd persoon of personen die ze invult.' for subject: [urn:oslo-toolchain:6167dc29af73007d7260e46fb1e366168ab445e1cbd31651873c4ffc6b786f72](all-transactie.jsonld#L4316), replace with 'van de'

2026-12-15T07:52:44.480Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Deel vd kost verbonden aan de uitvoering van de dienstverlening te betalen door de gebruiker.' for subject: [urn:oslo-toolchain:b7d626848942e24509d76f0470aedff1b777ec6dc666348e475097e1a9b561cc](all-transactie.jsonld#L4529), replace with 'van de'

2026-12-15T07:52:44.481Z warn: [JsonLdValidationService]: Found abbreviation 'EG' in sentence 'De overheids- en semioverheidsorganisaties die tot men zo tot de publieke sector kan rekenen worden in Europese richtlijn 2003/98/EG "openbaar lichaam" genoemd en gedefinieerd als: "de staat, zijn territoriale lichamen, publiekrechtelijke instellingen, en verenigingen gevormd door een of meer van deze lichamen of een of meer van deze publiekrechtelijke instellingen". En onder een publiekrechtelijke instelling verstaat men " iedere instelling die a) is opgericht met het specifieke doel te voorzien in behoeften van algemeen belang die niet van industriële of commerciële aard zijn, en b) rechtspersoonlijkheid heeft, en c) waarvan hetzij de activiteiten in hoofdzaak door de staat of zijn territoriale lichamen of andere publiekrechtelijke instellingen worden gefinancierd, hetzij het beheer is onderworpen aan toezicht door deze laatste, hetzij de leden van het bestuursorgaan, het leidinggevend orgaan of het toezichthoudend orgaan voor meer dan de helft door de staat, zijn territoriale lichamen of andere publiekrechtelijke instellingen zijn aangewezen.".

.' for subject: [urn:oslo-toolchain:8246085000c5db3d2b03fae739aeca194c1bbdfede59a59c9a80e487e8eb9965](all-transactie.jsonld#L348), replace with 'bijvoorbeeld'

2026-12-15T07:52:44.481Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Laat ook toe om ambsthalve posities weer te geven. Zo is een minister automatisch lid vd regering, ongeacht door welke persoon deze Functie wordt uitgeoefend.' for subject: [urn:oslo-toolchain:6167dc29af73007d7260e46fb1e366168ab445e1cbd31651873c4ffc6b786f72](all-transactie.jsonld#L4316), replace with 'van de'

2026-12-15T07:52:44.481Z warn: [JsonLdValidationService]: Found empty sentence for subject: [urn:oslo-toolchain:b7d626848942e24509d76f0470aedff1b777ec6dc666348e475097e1a9b561cc](all-transactie.jsonld#L4529)

2026-12-15T07:52:44.486Z info: [JsonLdValidationService]: Validation found 6 non-whitelisted assigned URIs

2026-12-15T07:52:44.486Z info: [JsonLdValidationService]: Validation found 5 sentences with spelling mistakes or abbreviations.

2026-12-15T07:52:44.486Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-15T07:52:44.486Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-15T07:52:44.486Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/transactie/pieter/all-transactie.jsonld -o /tmp/reportlines  

