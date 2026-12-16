#||# oslo-shacl-template-generator for language nl  

#||# -------------------------------------  

#||# command: oslo-shacl-template-generator --input /tmp/workspace/report4/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows/merged/merged_cultureel-erfgoed-basisregistratie_nl.jsonld --language nl --output /tmp/workspace/target/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows/shacl/cultureel-erfgoed-basisregistratie-SHACL_nl.jsonld --shapeBaseURI https://data.test-vlaanderen.be/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows# --applicationProfileURL https://data.test-vlaanderen.be/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows --constraint nodeKind --excludeClasses Eenheid Grootheid Valuta DateTime Edtf GeografischeNaam LangString String URI  

#||# oslo-shacl-template-generator for language en  

#||# -------------------------------------  

#||# command: oslo-shacl-template-generator --input /tmp/workspace/report4/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows/merged/merged_cultureel-erfgoed-basisregistratie_en.jsonld --language en --output /tmp/workspace/target/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows/shacl/cultureel-erfgoed-basisregistratie-SHACL_en.jsonld --shapeBaseURI https://data.test-vlaanderen.be/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows# --applicationProfileURL https://data.test-vlaanderen.be/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows --constraint nodeKind --excludeClasses Eenheid Grootheid Valuta DateTime Edtf GeografischeNaam LangString String URI  

Error: [ShaclTemplateGenerationService]: Unable to find the domain for subject "[urn:oslo-toolchain:c5b4bafafa5fd5999542c24f8d34f982c67f44f12f10b2e1547572f49fbaf92c](all-cultureel-erfgoed-basisregistratie.jsonld#L180)" which should act as a property.

    at ShaclTemplateGenerationService.createSubjectToShapeIdMap (/usr/local/lib/oslo/packages/oslo-generator-shacl-template/lib/ShaclTemplateGenerationService.js:152:31)

    at ShaclTemplateGenerationService.run (/usr/local/lib/oslo/packages/oslo-generator-shacl-template/lib/ShaclTemplateGenerationService.js:48:42)

    at /usr/local/lib/oslo/packages/oslo-core/lib/interfaces/AppRunner.js:37:33

    at process.processTicksAndRejections (node:internal/process/task_queues:105:5)

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows/all-cultureel-erfgoed-basisregistratie.jsonld -o /tmp/reportlines  

