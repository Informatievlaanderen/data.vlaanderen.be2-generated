#||# oslo-generator-html for language en  

#||# -------------------------------------  

#||# command: oslo-generator-html --input /tmp/workspace/report4/html/doc/applicatieprofiel/consent/erkendestandaard/pieter/html/int_consent_en.json --output /tmp/workspace/target/doc/applicatieprofiel/consent/erkendestandaard/pieter/index_en.html --stakeholders /tmp/workspace/report4/doc/applicatieprofiel/consent/erkendestandaard/pieter/stakeholders.json --metadata /tmp/workspace/report4/doc/applicatieprofiel/consent/erkendestandaard/pieter/html/meta_consent_en.json --specificationType ApplicationProfile --specificationName consent-ap_en.j2 consent-ap_nl.j2 --templates /tmp/workspace/report4/doc/applicatieprofiel/consent/erkendestandaard/pieter/templates --rootTemplate consent-ap_en.j2 --silent false --language en  

Template render error: (/tmp/workspace/report4/doc/applicatieprofiel/consent/erkendestandaard/pieter/templates/consent-ap_en.j2)

  Template render error: (/tmp/workspace/report4/doc/applicatieprofiel/consent/erkendestandaard/pieter/templates/consent-ap_en.j2)

  Error: template not found: purl-ap2_en.j2

    at Object._prettifyError (/usr/local/lib/oslo/node_modules/nunjucks/src/lib.js:32:11)

    at /usr/local/lib/oslo/node_modules/nunjucks/src/environment.js:464:19

    at Template.root [as rootRenderFunc] (eval at _compile (/usr/local/lib/oslo/node_modules/nunjucks/src/environment.js:527:18), <anonymous>:27:3)

    at Template.render (/usr/local/lib/oslo/node_modules/nunjucks/src/environment.js:454:10)

    at /usr/local/lib/oslo/node_modules/nunjucks/src/environment.js:301:27

    at createTemplate (/usr/local/lib/oslo/node_modules/nunjucks/src/environment.js:254:9)

    at handle (/usr/local/lib/oslo/node_modules/nunjucks/src/environment.js:265:11)

    at /usr/local/lib/oslo/node_modules/nunjucks/src/environment.js:276:9

    at next (/usr/local/lib/oslo/node_modules/nunjucks/src/lib.js:258:7)

    at Object.asyncIter (/usr/local/lib/oslo/node_modules/nunjucks/src/lib.js:263:3)

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/applicatieprofiel/consent/erkendestandaard/pieter/all-consent.jsonld -o /tmp/reportlines  

