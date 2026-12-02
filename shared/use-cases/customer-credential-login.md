---
id: customer-credential-login
titel: Present a company-issued customer credential in a defined channel
version: fce16ec4bab7
kontexte: []
sektoren:
- G
- L
- K
quelle: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#customer-credential-login
geaendert: '2026-11-23'
art: use-cases
stufe: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22customer-credential-login%22
pruefstelle: ''
pruefstellen_frage: ''
evidenz: hypothesis
credentials:
- swiss-e-id
- customer-credential
glossar: []
trust_flows: []
formular_aenderung: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

Ein Unternehmen, das entscheiden muss, ob eine Person am Schalter, im Callcenter, in der App oder bei einem Partner bestehende Kundschaft ist, könnte einen Kundennachweis akzeptieren, den es selbst in die Wallet ausgestellt hat, statt einer Kundenkarte oder wiederholter Identitätsprüfungen. Für die Anmeldung beim selben Unternehmen ist der Vorteil gegenüber Passkeys oder dem bestehenden Kontozugang nicht belegt. Das Design muss Holder Binding, Wiederherstellung nach Geräteverlust und eine allfällige Nutzung bei Partnern festlegen.
