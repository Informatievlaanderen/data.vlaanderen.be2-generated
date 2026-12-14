#||# oslo-shacl-template-generator for language nl  

#||# -------------------------------------  

#||# command: oslo-shacl-template-generator --input /tmp/workspace/report4/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows/merged/merged_cultureel-erfgoed-basisregistratie_nl.jsonld --language nl --output /tmp/workspace/target/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows/shacl/cultureel-erfgoed-basisregistratie-SHACL_nl.jsonld --shapeBaseURI https://data.test-vlaanderen.be/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows# --applicationProfileURL https://data.test-vlaanderen.be/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows  

Error: Child (urn:oslo-toolchain:1e7e9aff8c29da6aec265a74b988d21c31ce8aa288bbad99b0f610b37bd78113) or parent (urn:oslo-toolchain:80a21ef615ac12553f7753c9a65ee4c2b804ad9226d5b31a81c8e27ed8a2fc24) domain is missing!

    at ShaclTemplateGenerationService.handleRedefinedProperties (/usr/local/lib/oslo/packages/oslo-generator-shacl-template/lib/ShaclTemplateGenerationService.js:195:23)

    at ShaclTemplateGenerationService.run (/usr/local/lib/oslo/packages/oslo-generator-shacl-template/lib/ShaclTemplateGenerationService.js:97:14)

    at /usr/local/lib/oslo/packages/oslo-core/lib/interfaces/AppRunner.js:37:33

    at process.processTicksAndRejections (node:internal/process/task_queues:105:5)

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/cultureel-erfgoed-basisregistratie/ontwerpstandaard/feedback-knows/all-cultureel-erfgoed-basisregistratie.jsonld -o /tmp/reportlines  

