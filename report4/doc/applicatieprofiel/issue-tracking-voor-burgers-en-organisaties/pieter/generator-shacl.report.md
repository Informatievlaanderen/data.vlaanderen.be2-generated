#||# oslo-shacl-template-generator for language nl  

#||# -------------------------------------  

#||# command: oslo-shacl-template-generator --input /tmp/workspace/report4/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter/merged/merged_issue-tracking-voor-burgers-en-organisaties_nl.jsonld --language nl --output /tmp/workspace/target/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter/shacl/issue-tracking-voor-burgers-en-organisaties-SHACL_nl.jsonld --shapeBaseURI https://data.dev-vlaanderen.be/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter# --applicationProfileURL https://data.dev-vlaanderen.be/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter  

#||# oslo-shacl-template-generator for language en  

#||# -------------------------------------  

#||# command: oslo-shacl-template-generator --input /tmp/workspace/report4/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter/merged/merged_issue-tracking-voor-burgers-en-organisaties_en.jsonld --language en --output /tmp/workspace/target/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter/shacl/issue-tracking-voor-burgers-en-organisaties-SHACL_en.jsonld --shapeBaseURI https://data.dev-vlaanderen.be/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter# --applicationProfileURL https://data.dev-vlaanderen.be/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter  

Error: [ShaclTemplateGenerationService]: Unable to find the domain for subject "[urn:oslo-toolchain:df2b599df36e5aaa38a946f4ab7ff13ef5c1fac7b7c8c57fd805284adc2156fa](all-issue-tracking-voor-burgers-en-organisaties.jsonld#L191)" which should act as a property.

    at ShaclTemplateGenerationService.createSubjectToShapeIdMap (/usr/local/lib/oslo/packages/oslo-generator-shacl-template/lib/ShaclTemplateGenerationService.js:152:31)

    at ShaclTemplateGenerationService.run (/usr/local/lib/oslo/packages/oslo-generator-shacl-template/lib/ShaclTemplateGenerationService.js:48:42)

    at /usr/local/lib/oslo/packages/oslo-core/lib/interfaces/AppRunner.js:37:33

    at process.processTicksAndRejections (node:internal/process/task_queues:105:5)

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/applicatieprofiel/issue-tracking-voor-burgers-en-organisaties/pieter/all-issue-tracking-voor-burgers-en-organisaties.jsonld -o /tmp/reportlines  

