OAuth2.0 is a widely used standard that standardizes various options (i.e. flows) for authorization. As the financial sector requires higher security requirements and more granular control over data, which cannot be covered by OAuth, the FAPI (Financial-grade API) working group was founded. Its aim is to develop the requirements in a standard based on OAuth.

Many different extensions to OAuth 2.0 have been developed so far. With regard to the management of consents, the FAPI working group has developed the following documents:

[RFC 9396: OAuth 2.0 Rich Authorization Requests](https://datatracker.ietf.org/doc/html/rfc9396) 

[Grant Management for OAuth 2.0 (Draft)](https://openid.bitbucket.io/fapi/oauth-v2-grant-management.html) 

These standards are already in use in various countries, including England, Australia, Japan and South America.

For the Swiss market, no new standards should be developed in this regard, but rather those of the OpenID Foundation should be used. The main differences between the extensions are outlined below. This is followed by use cases that illustrate how implementation using FAPI works, before concrete measures for further work on this topic in the relevant APIs of the Common API working group are explained.

## Rich Authorization Requests
A major problem with OAuth 2.0 is that authorizations can only be granted very roughly. The scope parameter is used for this, which can be used, for example, to specify that a third-party application may access the user profile of the user who has granted the authorization. In relation to APIs, this means that a specific API endpoint can be called. However, as soon as more fine-grained control is required, e.g. restricting the third-party application's access to only credit card transactions for a specific credit card (if several are available), this cannot be restricted with OAuth 2.0 alone.

The standard for Rich Authorization Requests (RAR) was developed based on this consideration. This defines an additional request parameter authorization_details by means of which extended information on authorization is transmitted and signed accordingly by the authorization server. The resource server can then use this information to perform a correspondingly fine-grained authorization.

## Grant Management

Todo, @Michael Schläpfer 

## Example OAuth2.0 RAR for SFTI API

Todo, @all

[Um die Umsetzung für die SFTI APIs zu evaluieren, möchten wir beginnen einen Use-Case der Card API beispielhaft zu modellieren. Darauf aufbauend kann eine für SFTI passende Lösung entwickelt werden.]: #

[### Ausgangslage]: #

[Ein Unternehmen macht einen Vertrag mit einer Bank, und verteilt daraufhin entsprechende Kredit Karten an ihre Mitarbeiter. Das Unternehmen ist der rechtliche Partner der Bank für die Karten und haftet dafür. Die Karten jeweils sind aber auf die Mitarbeiter ausgestellt und werden auch von diesen benutzt.]: #

[### Szenario]: #

[Einerseits möchte das Unternehmen eine Übersicht über alle ihre Transaktionen haben. Dies funktioniert über eine Abfrage der Karte sowie deren Vertragspartner (=Unternehmen). Es können alle Transaktionen von allen Karten des Unternehmens zurück geschickt werden.]: #

[Möchte jedoch ein Mitarbeiter die Transaktionen abfragen, dürfen nicht alle Transaktionen des Unternehmens zurückgesendet werden, obwohl der gleiche Workflow genutzt wird (da selber Use Case). Hier kommt nun das OAuth 2.0 Rich Authorization Requests zum Zug: Hier können feingranular nur bestimmte Bereiche autorisiert und damit entsprechende Daten freigegeben werden. So werden durch die Autorisierung quasi alle Transaktionen ausgefiltert auf die der Mitarbeiter keinen Zugriff hat und bekommt damit am Ende exakt seine Transaktionen aufgelistet.]: #

[Detailliert wird der Workflow auf folgendem Flussdiagramm abgebildet:]: #

[Link auf https://github.com/CommonAPI-Admin/ca-consent/blob/1427359329c3e87b109c27ddc57b0a8daf30cb38/Consent_Img03.jpg in Markdown-Syntax]: #
