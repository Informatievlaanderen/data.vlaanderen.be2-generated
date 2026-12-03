#||# oslo-converter-ea for diagram OSLO-Notificatie-Basis

#||# -------------------------------------

#||# command: oslo-converter-ea --umlFile OSLO-Notificatie-Basis-AP.eap --diagramName OSLO-Notificatie-Basis --outputFile notificatie-basis.jsonld --specificationType ApplicationProfile --versionId doc/applicatieprofiel/notificatie/pieter --baseUri https://data.vlaanderen.be --debug true --publicationEnvironment https://data.dev-vlaanderen.be/

2026-12-03T14:12:03.184Z info: [ConnectorConverterHandler]: Ignoring hidden connector (Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Generiek:Agent:rapporteertAan)

2026-12-03T14:12:03.185Z info: [ConnectorConverterHandler]: Ignoring hidden connector (Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Dienst:PubliekeDienstverlening:isGerelateerdMet)

2026-12-03T14:12:03.185Z info: [ConnectorConverterHandler]: Ignoring hidden connector (Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Dienst:PubliekeDienstverlening:vereist)

2026-12-03T14:12:03.185Z info: [ConnectorConverterHandler]: Ignoring hidden connector (Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Organisatie:PubliekeOrganisatie:isVerantwoordelijkVoor)

2026-12-03T14:12:03.187Z info: Connector Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Notificatie:InformeerActie:(InformeerActie -> InformeerActie) is not an association with a source role. Ignoring this connector.

2026-12-03T14:12:03.188Z info: Connector Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Notificatie:Doelgroep:(Doelgroep -> AdministratieveEenheid) is not an association with a source role. Ignoring this connector.

2026-12-03T14:12:03.188Z info: Connector Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Notificatie:InformeerActie:(InformeerActie -> Notificatiebericht) is not an association with a source role. Ignoring this connector.

2026-12-03T14:12:03.188Z info: Connector Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Notificatie:Notificatiebericht:(Notificatiebericht -> Agent) is not an association with a source role. Ignoring this connector.

2026-12-03T14:12:03.188Z info: Connector Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Notificatie:InformeerActie:(InformeerActie -> PubliekeOrganisatie) is not an association with a source role. Ignoring this connector.

2026-12-03T14:12:03.188Z info: Connector Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Organisatie:PubliekeOrganisatie:(PubliekeOrganisatie -> Merk) is not an association with a source role. Ignoring this connector.

2026-12-03T14:12:03.189Z info: Connector Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Notificatie:Merk:(Merk -> PubliekeDienstverlening) is not an association with a source role. Ignoring this connector.

2026-12-03T14:12:03.189Z info: Connector Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Notificatie:InformeerActie:(InformeerActie -> PubliekeDienstverlening) is not an association with a source role. Ignoring this connector.

2026-12-03T14:12:03.189Z info: Connector Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Dienst:PubliekeDienstverlening:(PubliekeDienstverlening -> PubliekeOrganisatie) is not an association with a source role. Ignoring this connector.

2026-12-03T14:12:03.189Z info: Connector Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel:OSLO-Notificatie:Notificatiebericht:(Notificatiebericht -> Merk) is not an association with a source role. Ignoring this connector.

2026-12-03T14:12:03.189Z info: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model). Using fallback URI (http://todo.com/) instead.

2026-12-03T14:12:03.190Z warn: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model:OSLO²_applicatieprofiel_Notificatie_basisprofiel). Using fallback URI (http://todo.com/) instead.

2026-12-03T14:12:03.192Z warn: [ConnectorConverterHandler]: Connector (resulteertIn) does not have a package tag defined. Trying to determine the correct base URI based on the source and destination objects their package.

2026-12-03T14:12:03.192Z warn: [ConnectorConverterHandler]: Connector (kadertBinnen) does not have a package tag defined. Trying to determine the correct base URI based on the source and destination objects their package.

2026-12-03T14:12:03.192Z warn: [ConnectorConverterHandler]: Can not determine the correct base URI for connector (kadertBinnen) and the fallback URI (http://todo.com/) will be assigned.

2026-12-03T14:12:03.201Z warn: [ConnectorConverterHandler]: Unable to determine cardinality for connector (bestemmeling).

2026-12-03T14:12:03.201Z warn: [ConnectorConverterHandler]: Unable to determine cardinality for connector (heeftVerantwoordelijke).

#||# -------------------------------------

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/applicatieprofiel/notificatie/pieter/all-notificatie-basis.jsonld -o /tmp/reportlines  

