#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter/all-issue-tracking-voor-burgers-en-organisaties.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment data.vlaanderen.be --language nl  

2026-12-10T08:26:43.525Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-10T08:26:43.659Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://www.w3.org/ns/org#Organization for subject: [urn:oslo-toolchain:a2b165b404d158f723cb596aabfff6f56cc4f0873b2d65bf95b9082f273b60b2](all-issue-tracking-voor-burgers-en-organisaties.jsonld#L316)

2026-12-10T08:26:43.659Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://data.vlaanderen.be/ns/persoon#registratie for subject: [urn:oslo-toolchain:8a7d10e4e7add6483944e4a67d7a270766975d22d71e0090b55e25f06bc8572d](all-issue-tracking-voor-burgers-en-organisaties.jsonld#L1224)

2026-12-10T08:26:43.662Z warn: [JsonLdValidationService]: Found sentence without a '.': 'Het is aangeraden de mogelijke waarden voor de stellen als een skos:ConceptScheme (https://www.w3.org/TR/skos-primer/)' for subject: [urn:oslo-toolchain:44747d90c8c7e489384a7440178ae0226759b94047906da73f0af7ad7c19808c](all-issue-tracking-voor-burgers-en-organisaties.jsonld#L1847)

2026-12-10T08:26:43.665Z error: [JsonLdValidationService]: Found missing class or attribute (Meldingstype): [urn:oslo-toolchain:695932e444d1238c9f556afc2d4ddb269c8b06371dc6c5b8675aa79c0193aad7](all-issue-tracking-voor-burgers-en-organisaties.jsonld#L1836) in Application Profile

2026-12-10T08:26:43.665Z info: [JsonLdValidationService]: Validation found 2 non-whitelisted assigned URIs

2026-12-10T08:26:43.665Z info: [JsonLdValidationService]: Validation found 1 sentences with spelling mistakes or abbreviations.

2026-12-10T08:26:43.665Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-10T08:26:43.665Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-10T08:26:43.665Z info: [JsonLdValidationService]: Validation found 1 missing referenced classes or attributes.

#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter/all-issue-tracking-voor-burgers-en-organisaties.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment data.vlaanderen.be --language nl  

2026-12-10T08:26:44.689Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-10T08:26:44.800Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://www.w3.org/ns/org#Organization for subject: [urn:oslo-toolchain:a2b165b404d158f723cb596aabfff6f56cc4f0873b2d65bf95b9082f273b60b2](all-issue-tracking-voor-burgers-en-organisaties.jsonld#L316)

2026-12-10T08:26:44.800Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://data.vlaanderen.be/ns/persoon#registratie for subject: [urn:oslo-toolchain:8a7d10e4e7add6483944e4a67d7a270766975d22d71e0090b55e25f06bc8572d](all-issue-tracking-voor-burgers-en-organisaties.jsonld#L1224)

2026-12-10T08:26:44.802Z warn: [JsonLdValidationService]: Found sentence without a '.': 'Het is aangeraden de mogelijke waarden voor de stellen als een skos:ConceptScheme (https://www.w3.org/TR/skos-primer/)' for subject: [urn:oslo-toolchain:44747d90c8c7e489384a7440178ae0226759b94047906da73f0af7ad7c19808c](all-issue-tracking-voor-burgers-en-organisaties.jsonld#L1847)

2026-12-10T08:26:44.806Z error: [JsonLdValidationService]: Found missing class or attribute (Meldingstype): [urn:oslo-toolchain:695932e444d1238c9f556afc2d4ddb269c8b06371dc6c5b8675aa79c0193aad7](all-issue-tracking-voor-burgers-en-organisaties.jsonld#L1836) in Application Profile

2026-12-10T08:26:44.806Z info: [JsonLdValidationService]: Validation found 2 non-whitelisted assigned URIs

2026-12-10T08:26:44.806Z info: [JsonLdValidationService]: Validation found 1 sentences with spelling mistakes or abbreviations.

2026-12-10T08:26:44.807Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-10T08:26:44.807Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-10T08:26:44.807Z info: [JsonLdValidationService]: Validation found 1 missing referenced classes or attributes.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter/all-issue-tracking-voor-burgers-en-organisaties.jsonld -o /tmp/reportlines  

