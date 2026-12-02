#||# oslo-converter-ea for diagram OSLO-Consent-remapped2DPV

#||# -------------------------------------

#||# command: oslo-converter-ea --umlFile OSLO-Consent.eap --diagramName OSLO-Consent-remapped2DPV --outputFile consent.jsonld --specificationType ApplicationProfile --versionId doc/applicatieprofiel/consent/erkendestandaard/pieter --baseUri https://data.vlaanderen.be --debug true --publicationEnvironment https://data.dev-vlaanderen.be/

2026-12-02T13:17:01.577Z info: Connector Model:OSLO-Person:RegisteredPerson:(RegisteredPerson -> Agent) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.578Z info: Connector Model:REGORG:RegisteredOrganisation:(RegisteredOrganisation -> Agent) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.578Z info: Connector Model:DPV:Consent:(Consent -> DataSubject) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.579Z info: Connector Model:DPV:StorageDuration:(StorageDuration -> StorageCondition) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.579Z info: Connector Model:DPV:PersonalDataHandling:(PersonalDataHandling -> DataSubject) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.579Z info: Connector Model:DPV:PersonalDataHandling:(PersonalDataHandling -> Processing) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.579Z info: Connector Model:DPV:PersonalDataHandling:(PersonalDataHandling -> Recipient) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.580Z info: Connector Model:DPV:DataController:(DataController -> LegalEntity) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.580Z info: Connector Model:DPV:PersonalDataHandling:(PersonalDataHandling -> Purpose) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.580Z info: Connector Model:DPV:DataSubject:(DataSubject -> LegalEntity) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.580Z info: Connector Model:DPV:PersonalDataHandling:(PersonalDataHandling -> DataController) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.580Z info: Connector Model:DPV:LegalEntity:(LegalEntity -> Entity) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.580Z info: Connector Model:DPV:PersonalDataHandling:(PersonalDataHandling -> PersonalData) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.580Z info: Connector Model:DPV:Consent:(Consent -> LegalBasis) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.580Z info: Connector Model:DPV:PersonalDataHandling:(PersonalDataHandling -> DataProcessor) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.581Z info: Connector Model:DPV:Recipient:(Recipient -> LegalEntity) is not an association with a source role. Ignoring this connector.

2026-12-02T13:17:01.581Z info: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.581Z info: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:Model). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.581Z info: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.581Z warn: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:ADMS). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.581Z warn: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:PROV). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.581Z warn: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:DPV). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.582Z warn: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:DCTERMS). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.582Z warn: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:W3C-Person). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.582Z warn: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:OSLO-Person). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.582Z warn: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:ORG). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.582Z warn: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:REGORG). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.582Z warn: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:SupportPackage). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.582Z info: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:Model). Using fallback URI (http://todo.com/) instead.

2026-12-02T13:17:01.592Z warn: [ConverterHandler]: Entity with path Model:OSLO-Person:RegisteredPerson has already a value for label-en in language en, but will be overwritten.

2026-12-02T13:17:01.593Z warn: [ConverterHandler]: Entity with path Model:OSLO-Person:RegisteredPerson has already a value for label-en in language en, but will be overwritten.

#||# -------------------------------------

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/applicatieprofiel/consent/erkendestandaard/pieter/all-consent.jsonld -o /tmp/reportlines  

