#||# oslo-shacl-template-generator for language nl  

#||# -------------------------------------  

#||# command: oslo-shacl-template-generator --input /tmp/workspace/report4/doc/applicatieprofiel/generieke-terugmeldfaciliteit/pieter/merged/merged_generieke-terugmeldfaciliteit_nl.jsonld --language nl --output /tmp/workspace/target/doc/applicatieprofiel/generieke-terugmeldfaciliteit/pieter/shacl/generieke-terugmeldfaciliteit-SHACL_nl.jsonld --shapeBaseURI https://data.dev-vlaanderen.be/doc/applicatieprofiel/generieke-terugmeldfaciliteit/pieter# --applicationProfileURL https://data.dev-vlaanderen.be/doc/applicatieprofiel/generieke-terugmeldfaciliteit/pieter  

#||# oslo-shacl-template-generator for language en  

#||# -------------------------------------  

#||# command: oslo-shacl-template-generator --input /tmp/workspace/report4/doc/applicatieprofiel/generieke-terugmeldfaciliteit/pieter/merged/merged_generieke-terugmeldfaciliteit_en.jsonld --language en --output /tmp/workspace/target/doc/applicatieprofiel/generieke-terugmeldfaciliteit/pieter/shacl/generieke-terugmeldfaciliteit-SHACL_en.jsonld --shapeBaseURI https://data.dev-vlaanderen.be/doc/applicatieprofiel/generieke-terugmeldfaciliteit/pieter# --applicationProfileURL https://data.dev-vlaanderen.be/doc/applicatieprofiel/generieke-terugmeldfaciliteit/pieter  

Error: [ShaclTemplateGenerationService]: Unable to find the domain for subject "[urn:oslo-toolchain:fad36a6340c8e62fff878c0ebe10d5857c7f6aef61db5fd93e0c6b35feda18ef](all-generieke-terugmeldfaciliteit.jsonld#L328)" which should act as a property.

    at ShaclTemplateGenerationService.createSubjectToShapeIdMap (/usr/local/lib/oslo/packages/oslo-generator-shacl-template/lib/ShaclTemplateGenerationService.js:152:31)

    at ShaclTemplateGenerationService.run (/usr/local/lib/oslo/packages/oslo-generator-shacl-template/lib/ShaclTemplateGenerationService.js:48:42)

    at /usr/local/lib/oslo/packages/oslo-core/lib/interfaces/AppRunner.js:37:33

    at process.processTicksAndRejections (node:internal/process/task_queues:105:5)

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/applicatieprofiel/generieke-terugmeldfaciliteit/pieter/all-generieke-terugmeldfaciliteit.jsonld -o /tmp/reportlines  

