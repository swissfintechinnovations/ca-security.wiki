OAuth2.0 ist ein weitverbreiteter Standard, welcher verschiedene Möglichkeiten (i.e. Flows) für Authorization standardisiert. Da im Finanzsektor höhere Sicherheitsanforderungen sowie feingranularere Kontrolle über Daten benötigt wird, welches nicht von OAuth abgedeckt werden kann, hat sich die FAPI (Financial-grade API) Arbeitsgruppe gegründet. Sie hat eben das Ziel die Anforderungen in einem Standard basierend auf OAuth zu entwickeln.

So sind bisher viele verschiedene Erweiterungen von OAuth 2.0 erarbeitet worden. In Bezug auf das Management von Zustimmungen, hat die FAPI Arbeitsgruppe folgende Dokumente entwickelt:

[RFC 9396: OAuth 2.0 Rich Authorization Requests](https://datatracker.ietf.org/doc/html/rfc9396) 

[Grant Management for OAuth 2.0 (Draft)](https://openid.bitbucket.io/fapi/oauth-v2-grant-management.html) 

Diese Standards sind schon in verschiedenen Ländern, unter anderem in England, Australien, Japan und in Südamerika, im Einsatz.

Für den Schweizer Markt sollten keine neuen Standards diesbezüglich entwickelt, sondern auf jene der OpenID Foundation zurückgegriffen werden. Im folgenden werden zuerst die wesentlichen Unterschiede der Erweiterungen aufgezeigt. Anschliessend folgen Use Cases, welche die Funktionsweise der Umsetzung mittels FAPI veranschaulichen sollen, bevor konkrete Handlungsmassnahmen für die Weiterbearbeitung dieses Themas in den betroffenen APIs der Common API Arbeitsgruppe erläutert werden.

## Rich Authorization Requests
Ein wesentliches Problem von OAuth 2.0 ist, dass das Erteilen von Berechtigungen nur sehr grob erfolgen kann. Hierfür wird der scope Parameter verwendet, mittels welchem z.B. festgelegt werden kann, dass ein Drittapplikation auf das Benutzerprofil des Benutzers zugreifen darf, der die Berechtigung dazu erteilt hat. In Bezug auf APIs also, dass ein bestimmter API-Endpunkt aufgerufen werden kann. Sobald aber eine feingranularere Kontrolle erfolgen soll, z.B. eine Einschränkung der des Zugriffs der Drittapplikation auf ausschliesslich Kreditkartentransaktionen einer bestimmten Kreditkarte (bei mehreren verfügbaren) kann dies mit OAuth 2.0 alleine nicht eingeschränkt werden.

Aus dieser Überlegung heraus wurde der Standard für Rich Authorization Requests (RAR) entwickelt. Dieser definiert einen zusätzlichen Request Parameter authorization_details mittels welchem erweitere Informationen zur Autorisierung übermittelt und vom Autorisierungsserver entsprechend signiert werden. Mittels diesen Informationen kann der Ressource Server dann eine entsprechend feingranulare Autorisierung vornehmen.

## Grant Management

Todo, @Michael Schläpfer 

## Beispiel OAuth2.0 RAR für SFTI API
Um die Umsetzung für die SFTI APIs zu evaluieren, möchten wir beginnen einen Use-Case der Card API beispielhaft zu modellieren. Darauf aufbauend kann eine für SFTI passende Lösung entwickelt werden.

### Ausgangslage  

Ein Unternehmen macht einen Vertrag mit einer Bank, und verteilt daraufhin entsprechende Kredit Karten an ihre Mitarbeiter. Das Unternehmen ist der rechtliche Partner der Bank für die Karten und haftet dafür. Die Karten jeweils sind aber auf die Mitarbeiter ausgestellt und werden auch von diesen benutzt.

### Szenario

Einerseits möchte das Unternehmen eine Übersicht über alle ihre Transaktionen haben. Dies Funktinoiert über eine Abfrage der Karte sowie deren Vertragspartner (=Unternehmen). Es können alle Transaktionen von allen Karten des Unternehmens zurück geschickt werden.

Möchte jedoch ein Mitarbeiter die Tranaktionen abfragen, dürfen nicht alle Tranaktionen des Unternehmens zurückgesendet werden, obwohl der gleiche Workflow genutzt wird (da selber Use Case). Hier kommt nun das OAuth 2.0 Rich Authorization Requests zum Zug: Hier können feingranular nur bestimmte Bereiche authorisiert und damit entsprechende Daten freigegeben werden. So werden durch die Authorisierung quasi alle Transaktionen ausgefiltert auf die der MItarbeiter keinen Zugriff hat und bekommt damit am Ende exakt seine Transaktionen aufgelistet.

Detailliert wird der Workflow auf folgendem Flussdiagramm abgebildet:

![](https://github.com/CommonAPI-Admin/ca-consent/blob/1427359329c3e87b109c27ddc57b0a8daf30cb38/Consent_Img03.jpg)
