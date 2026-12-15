#||# oslo-webuniversum-json-generator for language nl  

#||# -------------------------------------  

#||# command: oslo-webuniversum-json-generator --input /tmp/workspace/report4/doc/vocabularium/transactie/pieter/merged/merged_transactie_nl.jsonld --output /tmp/workspace/report4/html/doc/vocabularium/transactie/pieter/html/int_transactie_nl.json --specificationType Vocabulary --language nl --publicationEnvironment https://data.dev-vlaanderen.be  

2026-12-15T08:04:32.673Z info: Unable to find the assigned URI for external class http://xmlns.com/foaf/0.1/name which acts as a parent. Using original URI as fallback.

2026-12-15T08:04:32.675Z info: Unable to find the assigned URI for external class http://xmlns.com/foaf/0.1/givenName which acts as a parent. Using original URI as fallback.

2026-12-15T08:04:32.675Z info: Unable to find the assigned URI for external class http://xmlns.com/foaf/0.1/name which acts as a parent. Using original URI as fallback.

Error: Unable to find the assigned URI for range http://www.w3.org/2004/02/skos/core#Concept of attribute [urn:oslo-toolchain:48fd69595541e6947938e337da557594782da17d83ad17d831419c196b9aea7d](all-transactie.jsonld#L3018).

    at JsonWebuniversumGenerationService.addPropertySpecificInformation (/usr/local/lib/oslo/packages/oslo-generator-json-webuniversum/lib/JsonWebuniversumGenerationService.js:272:19)

    at /usr/local/lib/oslo/packages/oslo-generator-json-webuniversum/lib/JsonWebuniversumGenerationService.js:192:95

    at process.processTicksAndRejections (node:internal/process/task_queues:105:5)

    at async Promise.all (index 4)

    at async JsonWebuniversumGenerationService.generateEntityData (/usr/local/lib/oslo/packages/oslo-generator-json-webuniversum/lib/JsonWebuniversumGenerationService.js:194:32)

    at async Promise.all (index 11)

    at async JsonWebuniversumGenerationService.run (/usr/local/lib/oslo/packages/oslo-generator-json-webuniversum/lib/JsonWebuniversumGenerationService.js:40:25)

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/transactie/pieter/all-transactie.jsonld -o /tmp/reportlines  

