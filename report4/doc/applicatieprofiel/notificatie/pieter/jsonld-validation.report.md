#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/applicatieprofiel/notificatie/pieter/all-notificatie-basis.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment data.vlaanderen.be --language nl  

2026-12-03T14:13:12.288Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-03T14:13:12.442Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/kadertBinnen for subject: [urn:oslo-toolchain:47d81fa2da279c2c1cff03c7acaa9d8c059bd3882e4842fe01ac211ac0002801](all-notificatie-basis.jsonld#L2375)

2026-12-03T14:13:12.442Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://schema.org/OpeningHoursSpecification for subject: [urn:oslo-toolchain:77c832475225a7d774131f82b7e43dbcda991b016a384e43e71fae3898be6b88](all-notificatie-basis.jsonld#L2861)

2026-12-03T14:13:12.446Z warn: [JsonLdValidationService]: Found abbreviation 'EG' in sentence 'De overheids- en semioverheidsorganisaties die tot men zo tot de publieke sector kan rekenen worden in Europese richtlijn 2003/98/EG "openbaar lichaam" genoemd en gedefinieerd als: "de staat, zijn territoriale lichamen, publiekrechtelijke instellingen, en verenigingen gevormd door een of meer van deze lichamen of een of meer van deze publiekrechtelijke instellingen". En onder een publiekrechtelijke instelling verstaat men " iedere instelling die a) is opgericht met het specifieke doel te voorzien in behoeften van algemeen belang die niet van industriële of commerciële aard zijn, en b) rechtspersoonlijkheid heeft, en c) waarvan hetzij de activiteiten in hoofdzaak door de staat of zijn territoriale lichamen of andere publiekrechtelijke instellingen worden gefinancierd, hetzij het beheer is onderworpen aan toezicht door deze laatste, hetzij de leden van het bestuursorgaan, het leidinggevend orgaan of het toezichthoudend orgaan voor meer dan de helft door de staat, zijn territoriale lichamen of andere publiekrechtelijke instellingen zijn aangewezen.".

.' for subject: [[urn:oslo-toolchain:b1e71dccc163d133dd167a35c8a22b698e9722310226def8bf67615fb0f083f0](all-notificatie-basis.jsonld#L2782)](all-notificatie-basis.jsonld#L192), replace with 'bijvoorbeeld'

2026-12-03T14:13:12.447Z warn: [JsonLdValidationService]: Found abbreviation 'Bvb' in sentence 'Bvb 'Rue Mercator' als string en 'fr' als taal.' for subject: [urn:oslo-toolchain:0456bfdba0cafccbd6bfe79bfec91e0ada2bf339dda1caf0647b8e94363979ca](all-notificatie-basis.jsonld#L2809), replace with 'bijvoorbeeld'

2026-12-03T14:13:12.453Z info: [JsonLdValidationService]: Validation found 2 non-whitelisted assigned URIs

2026-12-03T14:13:12.453Z info: [JsonLdValidationService]: Validation found 2 sentences with spelling mistakes or abbreviations.

2026-12-03T14:13:12.453Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-03T14:13:12.453Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-03T14:13:12.453Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/applicatieprofiel/notificatie/pieter/all-notificatie-basis.jsonld -o /tmp/reportlines  

