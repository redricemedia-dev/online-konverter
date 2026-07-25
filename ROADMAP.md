# ERGÄNZUNG ZUR ROADMAP – PREISMODELL, REGISTRIERUNG UND SICHERHEIT

## 1. Geschäftsmodell

Die Plattform wird als Freemium-SaaS betrieben.

Nutzer können die Konverter zunächst ohne Registrierung testen. Nach Verbrauch des kostenlosen Kontingents ist eine Registrierung mit kostenpflichtigem Abonnement erforderlich.

Das Modell soll leicht verständlich bleiben:

```text
Ohne Registrierung:
5 kostenlose Konvertierungen

Danach:
Registrierung und kostenpflichtiges Abonnement

Monatlich:
7,90 € netto

Jährlich:
79,00 € netto
```

Der Jahrespreis von 79,00 € netto entspricht rechnerisch weniger als zehn Monatszahlungen und bietet gegenüber der monatlichen Zahlung eine Ersparnis von 15,80 € netto.

Alle Preise werden im Frontend abhängig vom Nutzer und dessen Standort korrekt dargestellt:

* Nettopreis
* gegebenenfalls anfallende Umsatzsteuer
* Bruttopreis
* Abrechnungszeitraum
* Verlängerungsdatum
* Kündigungsbedingungen

---

# 2. Tarifstruktur

## Kostenloser Gastzugang

Eine Nutzung ohne Registrierung ist möglich.

### Enthalten

* maximal fünf erfolgreiche Konvertierungen
* grundlegende Konverter
* begrenzte Dateigröße
* jeweils eine Konvertierung gleichzeitig
* normale Warteschlange
* zeitlich begrenzter Download
* automatische Löschung der Dateien
* kein Konvertierungsverlauf
* keine dauerhafte Speicherung
* kein API-Zugang

Nur erfolgreich abgeschlossene Konvertierungen werden auf das Kontingent angerechnet.

Fehlgeschlagene Konvertierungen aufgrund technischer Probleme der Plattform werden nicht gezählt.

### Nach der fünften Konvertierung

Nach Verbrauch des kostenlosen Kontingents wird keine weitere Konvertierung gestartet.

Der Nutzer erhält eine eindeutige Mitteilung:

```text
Sie haben Ihre fünf kostenlosen Konvertierungen verwendet.

Erstellen Sie jetzt ein Konto und wählen Sie ein Monats- oder Jahresabonnement, um den Online-Konverter weiterhin zu nutzen.
```

Bereits hochgeladene Dateien dürfen nicht erst nach dem Upload überraschend blockiert werden. Das System prüft das verfügbare Kontingent deshalb vor dem Upload.

---

## Monatliches Abonnement

### Preis

**7,90 € netto pro Monat**

Zuzüglich der jeweils geltenden Umsatzsteuer.

### Eigenschaften

* monatliche Abrechnung
* automatische Verlängerung um jeweils einen Monat
* jederzeit zum Ende des laufenden Abrechnungszeitraums kündbar
* Zugriff bis zum Ende des bereits bezahlten Zeitraums
* keine rückwirkende Sperrung bereits bezahlter Leistungen

---

## Jährliches Abonnement

### Vorgeschlagener Preis

**79,00 € netto pro Jahr**

Zuzüglich der jeweils geltenden Umsatzsteuer.

### Eigenschaften

* jährliche Abrechnung
* automatische Verlängerung um jeweils ein Jahr
* günstiger als zwölf einzelne Monatszahlungen
* jederzeit zum Ende des laufenden Jahreszeitraums kündbar
* Zugriff bis zum Ende des bereits bezahlten Zeitraums

### Preisvergleich

```text
Monatliche Zahlung für 12 Monate:
12 × 7,90 € = 94,80 € netto

Jahresabonnement:
79,00 € netto

Ersparnis:
15,80 € netto pro Jahr
```

Auf der Preisseite wird das Jahresabonnement als wirtschaftlichste Variante hervorgehoben.

---

# 3. Leistungsumfang des kostenpflichtigen Tarifs

Der kostenpflichtige Tarif enthält zunächst:

* Nutzung aller freigeschalteten Standardkonverter
* deutlich mehr Konvertierungen als im Gastzugang
* größere Dateien
* mehrere Dateien pro Auftrag
* Batch-Konvertierungen
* bevorzugte Warteschlange
* Konvertierungsverlauf
* erneuter Download innerhalb der Speicherfrist
* gespeicherte Konvertierungseinstellungen
* keine Werbung
* E-Mail-Benachrichtigungen
* Verwaltung des Abonnements
* Rechnungsübersicht
* Sicherheitsbereich für das Benutzerkonto
* Zwei-Faktor-Authentifizierung

Für die erste Version sollte kein missverständliches „unbegrenzt“ versprochen werden.

Stattdessen gelten faire technische Nutzungsgrenzen, die normale private und geschäftliche Nutzung ermöglichen, aber automatisierten Missbrauch verhindern.

Beispiel:

* maximal 500 Konvertierungen pro Monat
* maximale Gesamtmenge pro Monat
* maximale Dateigröße je nach Dateityp
* begrenzte Anzahl paralleler Jobs
* Fair-Use-Regel für besonders rechenintensive Konvertierungen

Die konkreten Grenzen werden im Administrationsbereich konfigurierbar gemacht und vor der Veröffentlichung festgelegt.

---

# 4. Erkennung des kostenlosen Kontingents

Die fünf kostenlosen Konvertierungen dürfen nicht durch einfaches Löschen eines Cookies unbegrenzt wiederholt werden können.

Gleichzeitig muss die Erkennung datenschutzkonform und verhältnismäßig bleiben.

## Verwendete Merkmale

Das System kann mehrere Signale kombinieren:

* technisch notwendiges Browser-Cookie
* pseudonymisierte IP-Adresse
* zeitlich begrenzte Gerätekennung
* Session-ID
* Zeitpunkt der Konvertierungen
* Missbrauchs- und Rate-Limit-Daten

Es wird kein unnötiges aggressives Browser-Fingerprinting eingesetzt.

## Datenschutzgrundsatz

Die Gastkennung dient ausschließlich:

* der Zählung kostenloser Konvertierungen
* der Verhinderung automatisierten Missbrauchs
* der Absicherung der Plattform

Sie darf nicht für Werbung oder ein nutzerübergreifendes Tracking verwendet werden.

## Zählregeln

Eine Konvertierung wird nur gezählt, wenn:

* die Datei erfolgreich validiert wurde,
* der Konvertierungsjob erfolgreich abgeschlossen wurde,
* und eine verwendbare Ergebnisdatei erstellt wurde.

Nicht gezählt werden:

* abgebrochene Uploads
* beschädigte Dateien
* nicht unterstützte Dateien
* serverseitig fehlgeschlagene Jobs
* interne Systemfehler
* leere oder unbrauchbare Ergebnisdateien

---

# 5. Registrierung in zwei Schritten

Die Registrierung erfolgt bewusst nicht mit nur einem einzelnen Formular.

## Schritt 1 – Kontodaten erfassen

Der Nutzer gibt ein:

* E-Mail-Adresse
* sicheres Passwort
* Zustimmung zu Nutzungsbedingungen
* Bestätigung der Datenschutzerklärung
* optional Firmenname
* optional Rechnungsdaten

Nach dem Absenden wird das Konto noch nicht vollständig freigeschaltet.

Der Status lautet:

```text
PENDING_EMAIL_VERIFICATION
```

## Schritt 2 – E-Mail-Adresse bestätigen

Der Nutzer erhält eine E-Mail mit einem zeitlich begrenzten Bestätigungslink oder einem einmaligen Bestätigungscode.

Erst nach erfolgreicher Bestätigung wird das Konto aktiviert.

Der Status wechselt zu:

```text
ACTIVE
```

### Anforderungen an den Bestätigungslink

* kryptografisch sicherer Zufallstoken
* nur einmal verwendbar
* zeitlich begrenzt
* beispielsweise 30 Minuten gültig
* Token nur als Hash in der Datenbank speichern
* nach Benutzung sofort ungültig
* bei erneutem Versand vorherigen Token ungültig machen
* Rate-Limit für erneute E-Mail-Anforderungen

### Sicherheitsmeldung

```text
Wir haben Ihnen eine Bestätigungs-E-Mail gesendet.

Öffnen Sie den darin enthaltenen Link, um Ihre Registrierung abzuschließen. Der Link ist 30 Minuten gültig.
```

---

# 6. Zwei-Faktor-Authentifizierung

Zusätzlich zur zweistufigen Registrierung erhält die Plattform eine echte Zwei-Faktor-Authentifizierung.

## Unterstützte Methode

Für die erste Version wird TOTP verwendet.

Kompatible Anwendungen sind beispielsweise:

* Google Authenticator
* Microsoft Authenticator
* Authy
* 1Password
* Bitwarden
* andere TOTP-kompatible Anwendungen

SMS sollte nicht als primäre Sicherheitsmethode verwendet werden.

## Aktivierung

1. Nutzer öffnet den Bereich „Sicherheit“.
2. System erzeugt ein TOTP-Geheimnis.
3. QR-Code wird angezeigt.
4. Nutzer scannt den QR-Code mit seiner Authenticator-App.
5. Nutzer gibt einen aktuellen sechsstelligen Code ein.
6. System prüft den Code.
7. Zwei-Faktor-Authentifizierung wird aktiviert.
8. Nutzer erhält Wiederherstellungscodes.

## Wiederherstellungscodes

* beispielsweise zehn einmal verwendbare Codes
* nur gehasht speichern
* nach Benutzung einzeln ungültig machen
* Nutzer kann neue Codes erzeugen
* Erzeugung neuer Codes macht alle alten Codes ungültig
* Codes werden nur einmal vollständig angezeigt

## Verpflichtende Zwei-Faktor-Authentifizierung

Für folgende Konten ist Zwei-Faktor-Authentifizierung verpflichtend:

* Administratoren
* Support-Mitarbeiter
* technische Systemkonten mit Benutzerzugang
* Konten mit Zugriff auf Zahlungs- oder Nutzerdaten

Für normale Kundenkonten kann sie zunächst freiwillig angeboten werden. Später kann sie für sicherheitsrelevante Aktionen zusätzlich verlangt werden.

---

# 7. Sicherheitsfunktionen bei der Anmeldung

## Passwortanforderungen

* mindestens zwölf Zeichen
* Unterstützung langer Passphrasen
* keine unnötig niedrige Maximallänge
* Prüfung gegen bekannte kompromittierte Passwörter
* sichere Passwort-Hashfunktion
* bevorzugt Argon2id
* niemals Klartextspeicherung
* niemals Versand bestehender Passwörter per E-Mail

Großbuchstaben, Ziffern und Sonderzeichen können empfohlen werden. Entscheidender sind ausreichende Länge und die Vermeidung kompromittierter Passwörter.

## Schutz vor Anmeldeangriffen

* Rate-Limiting
* zunehmende Wartezeiten bei Fehlversuchen
* temporäre Sperre bei auffälligen Versuchen
* Bot-Schutz nur bei Bedarf
* Protokollierung fehlgeschlagener Anmeldungen
* Benachrichtigung bei verdächtigem Login
* keine Information, ob eine bestimmte E-Mail-Adresse registriert ist

Statt:

```text
Diese E-Mail-Adresse ist nicht registriert.
```

wird verwendet:

```text
Die eingegebenen Zugangsdaten sind nicht korrekt.
```

## Sitzungsverwaltung

Der Nutzer kann einsehen:

* aktuell angemeldete Geräte
* Zeitpunkt der letzten Aktivität
* ungefährer Standort
* verwendeter Browser
* verwendetes Betriebssystem

Mögliche Aktionen:

* einzelne Sitzung beenden
* alle anderen Sitzungen beenden
* alle Sitzungen beenden
* Gerät als vertrauenswürdig markieren
* vertrauenswürdiges Gerät entfernen

## Sicherheitsrelevante Aktionen

Für folgende Aktionen wird das Passwort oder der zweite Faktor erneut verlangt:

* E-Mail-Adresse ändern
* Passwort ändern
* Zwei-Faktor-Authentifizierung deaktivieren
* Zahlungsmethode ändern
* Rechnungsdaten ändern
* API-Schlüssel erzeugen
* alle Sitzungen beenden
* Konto löschen

---

# 8. Passwort vergessen

Der Prozess zum Zurücksetzen des Passworts verwendet keine Sicherheitsfragen.

## Ablauf

1. Nutzer gibt seine E-Mail-Adresse ein.
2. Das System zeigt immer dieselbe neutrale Antwort.
3. Bei vorhandenem Konto wird eine E-Mail gesendet.
4. Der Link enthält einen einmaligen Token.
5. Nutzer legt ein neues Passwort fest.
6. Alle bestehenden Sitzungen können beendet werden.
7. Der Token wird sofort ungültig.

## Neutrale Antwort

```text
Falls für diese E-Mail-Adresse ein Konto besteht, haben wir eine Nachricht mit weiteren Anweisungen gesendet.
```

## Sicherheit

* Token nur gehasht speichern
* kurze Gültigkeitsdauer
* nur einmal verwendbar
* Rate-Limit pro Konto und IP-Adresse
* keine Offenlegung registrierter E-Mail-Adressen
* Sicherheitsbenachrichtigung nach erfolgreicher Passwortänderung

---

# 9. E-Mail-System

Die Plattform benötigt einen eigenständigen zentralen Mail-Service.

E-Mails dürfen nicht unkontrolliert direkt aus verschiedenen Teilen der Anwendung versendet werden.

## Architektur

```text
Webanwendung oder API
→ E-Mail-Auftrag erstellen
→ Mail-Queue
→ Mail-Worker
→ SMTP- oder Transaktionsmail-Anbieter
→ Zustellstatus speichern
```

## Vorteile

* fehlgeschlagene E-Mails erneut senden
* Versand begrenzen
* Zustellung protokollieren
* Templates zentral verwalten
* keine Verzögerung der Benutzeranfrage
* Schutz vor doppeltem Versand
* klare Fehleranalyse

## Transaktionale E-Mails

Die erste Version benötigt:

* Registrierung bestätigen
* E-Mail-Adresse geändert
* Passwort zurücksetzen
* Passwort erfolgreich geändert
* Zwei-Faktor-Authentifizierung aktiviert
* Zwei-Faktor-Authentifizierung deaktiviert
* neue Anmeldung erkannt
* verdächtige Anmeldung erkannt
* Abonnement abgeschlossen
* Zahlung erfolgreich
* Zahlung fehlgeschlagen
* Abonnement gekündigt
* Abonnement läuft aus
* Rechnung verfügbar
* Konvertierung abgeschlossen
* Konvertierung fehlgeschlagen
* Konto zur Löschung vorgemerkt
* Konto endgültig gelöscht

---

# 10. Sicherheitsanforderungen für E-Mails

## Absenderauthentifizierung

Für die Versanddomain müssen eingerichtet werden:

* SPF
* DKIM
* DMARC
* TLS für die Übertragung
* getrennte Absenderadressen für System- und Supportnachrichten

Beispiele:

```text
noreply@domain.de
security@domain.de
billing@domain.de
support@domain.de
```

Antwortfähige E-Mails sollen eine funktionierende Supportadresse verwenden.

## Schutz sensibler Inhalte

E-Mails enthalten niemals:

* Passwörter
* vollständige Zahlungsdaten
* TOTP-Geheimnisse
* vollständige Wiederherstellungscodes
* interne Serverpfade
* technische Zugangsdaten
* dauerhaft gültige Download-Links

## Sichere Links

Links in Sicherheits-E-Mails müssen:

* HTTPS verwenden
* zeitlich begrenzt sein
* einen einmaligen Token verwenden
* nach erfolgreicher Nutzung ungültig werden
* keine sensiblen Daten direkt in der URL enthalten
* auf eine bekannte eigene Domain führen

## E-Mail-Änderung

Bei Änderung der E-Mail-Adresse werden beide Adressen informiert:

* alte E-Mail-Adresse: Sicherheitswarnung
* neue E-Mail-Adresse: Bestätigung erforderlich

Die Änderung wird erst nach Bestätigung abgeschlossen.

Bei verdächtiger Änderung kann der Nutzer über die alte Adresse einen Sicherungsprozess starten.

---

# 11. E-Mail-Versandkontrolle

## Schutz vor Missbrauch

* Versandlimit pro Konto
* Versandlimit pro IP-Adresse
* Limit für Bestätigungs-E-Mails
* Limit für Passwort-Reset-E-Mails
* Cooldown zwischen erneuten Anforderungen
* Erkennung ungewöhnlicher Versandmengen
* keine frei definierbaren Empfänger durch Nutzer
* keine frei definierbaren E-Mail-Inhalte
* keine offene Relay-Funktion

## Mail-Protokoll

Gespeichert werden:

* interne Nachrichten-ID
* Template
* Empfänger in geschützter oder maskierter Form
* Versandzeitpunkt
* Zustellstatus
* Fehlerkategorie
* Anzahl der Versuche
* Provider-Nachrichten-ID
* Ereignistyp

Passwörter, Tokens und vollständige sensible Inhalte werden nicht protokolliert.

## Statuswerte

```text
QUEUED
PROCESSING
SENT
DELIVERED
BOUNCED
FAILED
COMPLAINED
CANCELLED
```

Bei dauerhaften Bounces oder Spam-Beschwerden wird der weitere automatische Versand geprüft oder gesperrt.

---

# 12. Zahlungsabwicklung

Zahlungsdaten werden nicht selbst auf dem Server gespeichert.

Die Plattform nutzt einen etablierten Zahlungsdienstleister.

## Benötigte Funktionen

* monatliche Abonnements
* jährliche Abonnements
* automatische Verlängerung
* Kreditkartenzahlung
* gegebenenfalls SEPA
* Rechnungsstellung
* Umsatzsteuerberechnung
* Zahlungsbestätigung
* fehlgeschlagene Zahlungen
* Kündigung
* Tarifwechsel
* Erstattungen
* Webhooks
* Kundenportal

## Mögliche Zahlungsstatus

```text
TRIAL
ACTIVE
PAST_DUE
PAYMENT_FAILED
CANCEL_AT_PERIOD_END
CANCELLED
SUSPENDED
```

## Fehlgeschlagene Zahlung

Bei fehlgeschlagener Zahlung:

1. Nutzer wird informiert.
2. Zahlungsdienstleister versucht die Zahlung gegebenenfalls erneut.
3. Es gilt eine kurze Kulanzfrist.
4. Danach wird das Konto eingeschränkt.
5. Sicherheits- und Rechnungsdaten bleiben zugänglich.
6. Neue Konvertierungen werden blockiert.
7. Das Konto wird nicht sofort gelöscht.

---

# 13. Kündigung und Verlängerung

Nutzer müssen ihr Abonnement direkt im Kundenbereich kündigen können.

Eine Kündigung darf nicht ausschließlich per E-Mail oder Supportanfrage möglich sein.

## Nach der Kündigung

* keine weitere automatische Verlängerung
* Nutzung bis zum Ende des bezahlten Zeitraums
* klare Anzeige des Enddatums
* Möglichkeit zur Reaktivierung
* keine versteckten Kündigungshürden

Beispiel:

```text
Ihr Abonnement wurde gekündigt.

Sie können den Online-Konverter noch bis zum 31. August 2026 nutzen. Danach wird Ihr Konto auf den kostenlosen Status zurückgesetzt.
```

---

# 14. Rechnungen und Steuern

Der Nutzerbereich enthält:

* Rechnungsanschrift
* Firmenname
* Land
* Umsatzsteuer-ID
* Rechnungsübersicht
* Rechnungsnummer
* Rechnungsdatum
* Leistungszeitraum
* Nettobetrag
* Umsatzsteuer
* Bruttobetrag
* PDF-Download

Die Umsatzsteuerberechnung muss unterscheiden zwischen:

* Privatkunden
* deutschen Geschäftskunden
* EU-Geschäftskunden mit gültiger Umsatzsteuer-ID
* EU-Privatkunden
* Kunden außerhalb der EU

Die konkrete steuerliche Umsetzung wird vor dem Produktivstart mit der Buchhaltung beziehungsweise Steuerberatung abgestimmt.

---

# 15. Erweiterung des Datenmodells

## User

```text
id
email
email_verified_at
password_hash
status
locale
country
company_name
vat_id
two_factor_enabled
created_at
updated_at
last_login_at
deleted_at
```

## Subscription

```text
id
user_id
plan_id
billing_interval
status
provider
provider_customer_id
provider_subscription_id
current_period_start
current_period_end
cancel_at_period_end
cancelled_at
created_at
updated_at
```

## Plan

```text
id
name
slug
monthly_price_net
yearly_price_net
currency
monthly_conversion_limit
maximum_file_size
maximum_parallel_jobs
batch_enabled
history_enabled
active
created_at
updated_at
```

## Guest Usage

```text
id
guest_identifier_hash
successful_conversions
first_seen_at
last_seen_at
expires_at
blocked_at
```

## Email Verification Token

```text
id
user_id
token_hash
expires_at
used_at
created_at
```

## Password Reset Token

```text
id
user_id
token_hash
expires_at
used_at
created_at
```

## Two-Factor Recovery Code

```text
id
user_id
code_hash
used_at
created_at
```

## User Session

```text
id
user_id
session_token_hash
ip_hash
user_agent
last_active_at
expires_at
revoked_at
created_at
```

## Email Message

```text
id
user_id
template
recipient
status
provider_message_id
attempt_count
last_error_code
queued_at
sent_at
delivered_at
failed_at
```

---

# 16. Erweiterung des Administrationsbereichs

## Tarifverwaltung

Administratoren können verwalten:

* Monats- und Jahrespreis
* Währung
* Steuerdarstellung
* Konvertierungslimit
* Dateigrößenlimit
* parallele Jobs
* verfügbare Konverter
* Batch-Funktionen
* Speicherfrist
* Tarif aktiv oder inaktiv
* Kennzeichnung als empfohlen

## Abonnementverwaltung

* aktive Abonnements
* monatliche Abonnements
* jährliche Abonnements
* gekündigte Abonnements
* fehlgeschlagene Zahlungen
* Kulanzfristen
* nächste Verlängerungen
* manuell gewährte Laufzeiten
* Erstattungsstatus
* Zahlungsanbieter-Status

## Sicherheitsübersicht

* fehlgeschlagene Logins
* gesperrte Konten
* verdächtige IP-Adressen
* ungewöhnliche Sitzungen
* Passwort-Reset-Anforderungen
* fehlgeschlagene Zwei-Faktor-Prüfungen
* Administratoraktionen
* Sicherheitshinweise

## E-Mail-Übersicht

* wartende Nachrichten
* versendete Nachrichten
* fehlgeschlagene Nachrichten
* Bounces
* Spam-Beschwerden
* erneuter Versand
* Template-Vorschau
* Providerstatus
* Versandstatistik

---

# 17. Benutzerbereich

Der Benutzerbereich erhält folgende Navigation:

```text
Dashboard
Konvertieren
Meine Konvertierungen
Abonnement
Rechnungen
Zahlungsmethode
Profil
Sicherheit
Angemeldete Geräte
E-Mail-Einstellungen
Konto löschen
```

## Dashboard

Anzeige von:

* aktuellem Tarif
* monatlicher oder jährlicher Abrechnung
* nächstem Abrechnungsdatum
* verwendeten Konvertierungen
* verbleibendem Kontingent
* belegtem Speicher
* letzten Konvertierungen
* Sicherheitsstatus
* Zwei-Faktor-Status

---

# 18. Angepasster Registrierungs- und Zahlungsablauf

## Nach Verbrauch der fünf kostenlosen Konvertierungen

```text
Kostenloses Kontingent verbraucht
→ Tarifseite anzeigen
→ monatlich oder jährlich auswählen
→ E-Mail-Adresse und Passwort eingeben
→ E-Mail-Adresse bestätigen
→ Zahlungsdaten eingeben
→ Zahlung abschließen
→ Konto aktivieren
→ Konvertierung fortsetzen
```

Der zuvor ausgewählte Konverter und seine Einstellungen sollten erhalten bleiben, damit der Nutzer nach der Registrierung nicht von vorn beginnen muss.

Aus Sicherheits- und Datenschutzgründen darf eine hochgeladene Datei während eines längeren Registrierungs- oder Zahlungsvorgangs jedoch nur kurzzeitig gespeichert werden.

---

# 19. Angepasste MVP-Anforderungen

Das MVP ist erst abgeschlossen, wenn zusätzlich folgende Funktionen vorhanden sind:

* fünf kostenlose Konvertierungen ohne Registrierung
* zuverlässige Gastkontingent-Zählung
* Blockierung weiterer Gastkonvertierungen
* zweistufige Registrierung
* E-Mail-Bestätigung
* sichere Anmeldung
* Passwort-zurücksetzen-Funktion
* Monatsabonnement für 7,90 € netto
* Jahresabonnement
* Zahlungsanbieter-Anbindung
* automatische Verlängerung
* Kündigung im Benutzerkonto
* Rechnungsübersicht
* E-Mail-Queue
* zentrale E-Mail-Templates
* Sicherheitsbenachrichtigungen
* freiwillige Zwei-Faktor-Authentifizierung für Kunden
* verpflichtende Zwei-Faktor-Authentifizierung für Administratoren
* Sitzungsverwaltung
* Rate-Limiting
* Audit-Log für sicherheitsrelevante Aktionen

---

# 20. Ergänzte Entwicklungsreihenfolge

## Meilenstein 1 – Konvertierungskern

* Upload
* Validierung
* Job-Queue
* Worker
* PNG → JPG
* Download
* automatische Löschung

## Meilenstein 2 – Gastnutzung

* Gastkennung
* Zählung erfolgreicher Konvertierungen
* fünf kostenlose Konvertierungen
* Rate-Limiting
* Hinweis auf verbleibendes Kontingent
* Bezahlschranke nach der fünften Konvertierung

## Meilenstein 3 – Benutzerkonten

* Registrierung
* E-Mail-Bestätigung
* Anmeldung
* Passwort zurücksetzen
* Sitzungsverwaltung
* Sicherheitsprotokoll
* Zwei-Faktor-Authentifizierung

## Meilenstein 4 – E-Mail-Infrastruktur

* Mail-Queue
* Mail-Worker
* Template-System
* SPF
* DKIM
* DMARC
* Zustellstatus
* Bounce-Verarbeitung
* Versandlimits

## Meilenstein 5 – Abonnements

* Monatsplan
* Jahresplan
* Zahlungsanbieter
* Webhooks
* Tarifstatus
* Verlängerung
* fehlgeschlagene Zahlungen
* Kündigung
* Rechnungen

## Meilenstein 6 – Benutzer- und Adminbereich

* Nutzungsdashboard
* Abonnementverwaltung
* Rechnungsübersicht
* Sicherheitsbereich
* Sitzungsübersicht
* Tarifverwaltung
* Zahlungsstatus
* E-Mail-Protokolle
* Sicherheitsereignisse

## Meilenstein 7 – öffentliche Testphase

* vollständiger Gastablauf
* vollständiger Registrierungsablauf
* Testzahlungen
* Monats- und Jahresabonnement
* E-Mail-Zustellung
* Sicherheitsprüfung
* Belastungstest
* Datenschutzprüfung
* Veröffentlichung auf der Subdomain

---

# 21. Verbindliches Ausgangsmodell

Für den Projektstart gilt damit:

```text
Gast:
5 erfolgreiche Konvertierungen kostenlos

Danach:
Registrierung erforderlich

Registrierung:
zweistufig mit E-Mail-Bestätigung

Anmeldung:
Passwort plus optionale Zwei-Faktor-Authentifizierung

Administratoren:
verpflichtende Zwei-Faktor-Authentifizierung

Monatsabonnement:
7,90 € netto pro Monat

Jahresabonnement:
79,00 € netto pro Jahr

Dateien:
nur temporäre Speicherung und automatische Löschung

E-Mails:
zentraler Queue-basierter Versand mit Sicherheits- und Zustellkontrollen
```
