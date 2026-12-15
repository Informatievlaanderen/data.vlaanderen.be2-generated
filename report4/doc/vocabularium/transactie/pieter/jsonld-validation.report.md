#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/vocabularium/transactie/pieter/all-transactie.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType Vocabulary --publicationEnvironment data.vlaanderen.be --language nl  

2026-12-15T12:01:52.342Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-15T12:01:52.524Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://lod.milieuinfo.be/ns/dossier for subject: [urn:oslo-toolchain:9e5e0c767f5217007a01e9bda12791b3efcbb7039bfb8644a83b1f10ad7e0d8e](all-transactie.jsonld#L719)

2026-12-15T12:01:52.524Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/consument for subject: [urn:oslo-toolchain:4ccb5b24b4247a1e321720f81e5570679772601eb8f86ca473454a4bc95d474f](all-transactie.jsonld#L3699)

2026-12-15T12:01:52.524Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/participant for subject: [urn:oslo-toolchain:cd24bab5816b29b8ef7c3107cd592d6b2218b3f2ed5c104f99d4911787b48350](all-transactie.jsonld#L3805)

2026-12-15T12:01:52.524Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/Participatie.PubliekeDienstverlening%20(consumptie) for subject: [urn:oslo-toolchain:5f641e0c8bd27b0476efd9cdb893d2c55165be3e673376f26f466367afb190c4](all-transactie.jsonld#L3831)

2026-12-15T12:01:52.524Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/Participatie.Agent for subject: [urn:oslo-toolchain:1dba2ceab2a9b9b989bbc9e5ed146f1dd59e08117212544d969a0fd33d403c14](all-transactie.jsonld#L3857)

2026-12-15T12:01:52.527Z warn: [JsonLdValidationService]: Found abbreviation 'EG' in sentence 'De overheids- en semioverheidsorganisaties die tot men zo tot de publieke sector kan rekenen worden in Europese richtlijn 2003/98/EG "openbaar lichaam" genoemd en gedefinieerd als: "de staat, zijn territoriale lichamen, publiekrechtelijke instellingen, en verenigingen gevormd door een of meer van deze lichamen of een of meer van deze publiekrechtelijke instellingen". En onder een publiekrechtelijke instelling verstaat men " iedere instelling die a) is opgericht met het specifieke doel te voorzien in behoeften van algemeen belang die niet van industriële of commerciële aard zijn, en b) rechtspersoonlijkheid heeft, en c) waarvan hetzij de activiteiten in hoofdzaak door de staat of zijn territoriale lichamen of andere publiekrechtelijke instellingen worden gefinancierd, hetzij het beheer is onderworpen aan toezicht door deze laatste, hetzij de leden van het bestuursorgaan, het leidinggevend orgaan of het toezichthoudend orgaan voor meer dan de helft door de staat, zijn territoriale lichamen of andere publiekrechtelijke instellingen zijn aangewezen.".

.' for subject: [urn:oslo-toolchain:8246085000c5db3d2b03fae739aeca194c1bbdfede59a59c9a80e487e8eb9965](all-transactie.jsonld#L420), replace with 'bijvoorbeeld'

2026-12-15T12:01:52.532Z info: [JsonLdValidationService]: Validation found 5 non-whitelisted assigned URIs

2026-12-15T12:01:52.533Z info: [JsonLdValidationService]: Validation found 1 sentences with spelling mistakes or abbreviations.

2026-12-15T12:01:52.533Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-15T12:01:52.533Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-15T12:01:52.533Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/transactie/pieter/all-transactie.jsonld -o /tmp/reportlines  

