#||# oslo-webuniversum-json-generator for language nl  

#||# -------------------------------------  

#||# command: oslo-webuniversum-json-generator --input /tmp/workspace/report4/doc/vocabularium/transactie/pieter/merged/merged_transactie_nl.jsonld --output /tmp/workspace/report4/html/doc/vocabularium/transactie/pieter/html/int_transactie_nl.json --specificationType Vocabulary --language nl --publicationEnvironment https://data.dev-vlaanderen.be  

2026-12-15T10:21:26.263Z info: Unable to find the assigned URI for external class http://xmlns.com/foaf/0.1/name which acts as a parent. Using original URI as fallback.

2026-12-15T10:21:26.265Z info: Unable to find the assigned URI for external class http://xmlns.com/foaf/0.1/givenName which acts as a parent. Using original URI as fallback.

2026-12-15T10:21:26.265Z info: Unable to find the assigned URI for external class http://xmlns.com/foaf/0.1/name which acts as a parent. Using original URI as fallback.

Error: Unable to find the assigned URI for range http://www.w3.org/2004/02/skos/core#Concept of attribute [urn:oslo-toolchain:118da3fc94f8a746b99a91c3d397d44d81de565646ebc0eb61795ef71d3d05f2](all-transactie.jsonld#L3192).

    at JsonWebuniversumGenerationService.addPropertySpecificInformation (/usr/local/lib/oslo/packages/oslo-generator-json-webuniversum/lib/JsonWebuniversumGenerationService.js:272:19)

    at /usr/local/lib/oslo/packages/oslo-generator-json-webuniversum/lib/JsonWebuniversumGenerationService.js:192:95

    at process.processTicksAndRejections (node:internal/process/task_queues:105:5)

    at async Promise.all (index 6)

    at async JsonWebuniversumGenerationService.generateEntityData (/usr/local/lib/oslo/packages/oslo-generator-json-webuniversum/lib/JsonWebuniversumGenerationService.js:194:32)

    at async Promise.all (index 14)

    at async JsonWebuniversumGenerationService.run (/usr/local/lib/oslo/packages/oslo-generator-json-webuniversum/lib/JsonWebuniversumGenerationService.js:40:25)

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/transactie/pieter/all-transactie.jsonld -o /tmp/reportlines  

