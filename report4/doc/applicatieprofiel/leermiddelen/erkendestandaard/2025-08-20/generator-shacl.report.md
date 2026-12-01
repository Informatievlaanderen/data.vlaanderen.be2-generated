#||# oslo-shacl-template-generator for language nl  

#||# -------------------------------------  

#||# command: oslo-shacl-template-generator --input /tmp/workspace/report4/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20/merged/merged_leermiddelen_nl.jsonld --language nl --output /tmp/workspace/target/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20/shacl/leermiddelen-SHACL_nl.jsonld --shapeBaseURI https://data.test-vlaanderen.be/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20# --applicationProfileURL https://data.test-vlaanderen.be/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20  

#||# oslo-shacl-template-generator for language en  

#||# -------------------------------------  

#||# command: oslo-shacl-template-generator --input /tmp/workspace/report4/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20/merged/merged_leermiddelen_en.jsonld --language en --output /tmp/workspace/target/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20/shacl/leermiddelen-SHACL_en.jsonld --shapeBaseURI https://data.test-vlaanderen.be/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20# --applicationProfileURL https://data.test-vlaanderen.be/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20  

Error: [ShaclTemplateGenerationService]: Unable to find the domain for subject "[urn:oslo-toolchain:50dfbacf4623c8d7ec68bd35541fb685e7c5ec2697d6685e30a757ef89247656](all-leermiddelen.jsonld#L156)" which should act as a property.

    at ShaclTemplateGenerationService.createSubjectToShapeIdMap (/usr/local/lib/oslo/packages/oslo-generator-shacl-template/lib/ShaclTemplateGenerationService.js:152:31)

    at ShaclTemplateGenerationService.run (/usr/local/lib/oslo/packages/oslo-generator-shacl-template/lib/ShaclTemplateGenerationService.js:48:42)

    at /usr/local/lib/oslo/packages/oslo-core/lib/interfaces/AppRunner.js:37:33

    at process.processTicksAndRejections (node:internal/process/task_queues:105:5)

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/applicatieprofiel/leermiddelen/erkendestandaard/2025-08-20/all-leermiddelen.jsonld -o /tmp/reportlines  

