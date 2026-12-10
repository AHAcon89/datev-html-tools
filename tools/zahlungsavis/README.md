# Zahlungsavis-OPOS-Abgleich

Liest ein Zahlungsavis als PDF, gleicht die Rechnungsnummern mit den offenen Posten der Debitoren
oder Kreditoren ab und übergibt die Ausgleichsbuchungen als Buchungsstapel an DATEV.

**Download:** [`zahlungsavis.html`](https://github.com/AHAcon89/datev-html-tools/releases/latest/download/zahlungsavis.html) – lädt die aktuelle Version direkt herunter.
**Aktuelle Version:** 2.4.0
**Schreibt in DATEV:** ja, als Buchungsstapel (nicht festgeschrieben)

## Einrichtung
Wie Sie DATEVconnect einrichten und wo Sie die DATEVconnect-Adresse anpassen (zum Beispiel für
HTTPS), zeigt dieses Video:
[DATEVconnect einrichten und Adresse anpassen](https://player.mediadelivery.net/play/580639/cee2ac57-08a7-461d-ae62-c6ada641977d)

Die Adresse steht ganz oben in der Datei im Block `KONFIGURATION`, siehe auch
[DATEVconnect-Adresse anpassen](../../README.md#datevconnect-adresse-anpassen).

## Was das Tool macht
- Liest die Textebene des PDF direkt im Browser. Die Positionstabelle erkennt es unabhängig vom
  Layout des Absenders, dazu Avis-Nummer, Zahldatum und Avis-Gesamtbetrag. Englische Beschriftungen
  wie „Total Payment“ oder „Date“ versteht es auch.
- Liest auch eingescannte Avise, wenn der Scan bereits eine Textebene hat (zum Beispiel von der
  Texterkennung des Scanners). Einzelne Störzeichen aus der Texterkennung stören dabei nicht.
- Schlägt die Spalte mit der Rechnungsnummer vor. Sie bestätigen den Vorschlag oder wählen eine
  andere Spalte per Klick auf den Spaltenkopf. Die übrigen Nummernspalten dienen als Fallback.
  Spalten, deren Werte nicht ins Belegfeld 1 passen (zum Beispiel mit Kommas), schlägt es nur
  nachrangig vor.
- Liest auch Sammelavise, die nach Empfängern gruppiert sind: Gruppenkopf mit Name und
  Kontonummer, darunter die Rechnungen, danach eine Zeile „Summe …“ mit oder ohne Zwischensumme.
  Alle Gruppen bilden eine Tabelle. Die Kontonummer aus dem Gruppenkopf entscheidet, wenn dieselbe
  Rechnungsnummer bei mehreren Personenkonten offen ist.
- Ermittelt Zahlbetrag und Skonto je Position über die Summenprobe gegen den Avis-Gesamtbetrag.
  Weist das Avis keinen Zahlbetrag aus, gilt eine „Gesamtsumme“ unter der Tabelle, sofern das Avis
  nur eine Betragsspalte hat.
- Liest die offenen Posten der Debitoren und Kreditoren und vergleicht die Rechnungsnummer mit
  Belegfeld 1, ohne Leerzeichen und ohne Groß-/Kleinschreibung. Daraus erkennt es, ob es sich um
  einen Zahlungseingang (Debitoren) oder Zahlungsausgang (Kreditoren) handelt.
- Zeigt je Position einen Status: Treffer, Betrag weicht ab, mehrere offene Posten (Auswahl nötig)
  oder kein offener Posten. Vorgewählt sind nur Treffer und Positionen ohne offenen Posten.
- Steht dieselbe Rechnung mehrfach im Avis, prüft es die Positionen gemeinsam: Treffer nur, wenn
  ihre Summe dem offenen Posten entspricht (zum Beispiel zwei Raten). Eine doppelt bezahlte Rechnung
  ist deshalb nicht vorgewählt.
- Bucht gegen ein Verrechnungskonto, mit dem Belegfeld 1 des offenen Postens, damit DATEV den
  Posten ausgleicht. Positionen ohne offenen Posten gehen auf ein Auffangkonto
  (Buchungstext „Klärung o. OP: …").
- Skonto mit Steuerschlüssel nach dem Steuersatz des offenen Postens:
  Kreditoren 19 % → 401, 7 % → 402 · Debitoren 19 % → 101, 7 % → 102 · sonst 40.
- Kreditoren: Den Skonto-Sachverhalt ordnet es nach Gegenkonto und Kontenrahmen ein, über das
  Skontofeld bei Waren und RHB, sonst als Korrekturbuchung auf dem Gegenkonto:
  SKR 03: 3000–3099 RHB, 3100–3599 Waren · SKR 04: 5100–5199 RHB, 5200–5599 und 5900–5999 Waren.
  Den Sachverhalt können Sie auch fest wählen. Debitoren: Skontofeld ohne Skontotyp.
- Teilt Skonto anteilig auf, wenn eine Rechnung mehrere Konten oder Steuersätze enthält.
- Übergibt einen Buchungsstapel (Bezeichnung „Avis <Avis-Nummer>", änderbar). Den Stapel können Sie
  vorher als JSON ansehen und herunterladen.

## Bitte beachten
- Nur PDFs mit Textebene. Eingescannte Avise ohne Textebene kann das Tool nicht lesen, eine
  Texterkennung (OCR) gibt es nicht. Hat nur ein Teil der Seiten eine Textebene, weist das Tool auf
  die übrigen Seiten hin: Positionen dort fehlen und sind in DATEV von Hand zu buchen.
- Prüfen Sie die Spaltenwahl: Die gewählte Spalte muss die Nummer enthalten, die in DATEV im
  Belegfeld 1 des offenen Postens steht.
- Sammelavis: Die Kontonummer im Gruppenkopf nutzt das Tool nur, wenn sie so viele Stellen hat wie
  Ihre Personenkonten. Passt sie bei mindestens einer Position zum offenen Posten, gelten alle
  Kontonummern des Avis als DATEV-Konten. Positionen, deren offener Posten auf einem anderen Konto
  steht, sind dann nicht vorgewählt.
- Das **Verrechnungskonto** ist mit dem Geldtransitkonto des Kontenrahmens vorbelegt: SKR 03 1360,
  SKR 04 1460, bei längeren Sachkonten mit angehängten Nullen (zum Beispiel 13600). Bei anderen
  Kontenrahmen tragen Sie das Konto selbst ein. Ein von Hand erfasstes Konto setzt das Tool zurück,
  wenn Sie zu einem Mandanten mit anderem Kontenrahmen oder anderer Sachkontenlänge wechseln.
- Das Buchungsdatum ist das Zahldatum aus dem Avis. Es muss im gewählten Wirtschaftsjahr liegen.
- Das **Auffangkonto** ist Pflicht, sobald eine gewählte Position keinen offenen Posten hat.
- Liefert DATEVconnect zum offenen Posten keinen Steuersatz, setzt das Tool Steuerschlüssel 40 und
  weist darauf hin.
- Positionen, deren Skonto sich nicht sicher buchen lässt, sperrt das Tool. Buchen Sie diese in
  DATEV von Hand.
- Das Tool merkt sich eine Übergabe nur bis zum Neuladen der Seite. Übergeben Sie dasselbe Avis
  danach erneut, entsteht ein zweiter Stapel in DATEV.
- Prüfen Sie den Stapel in DATEV, besonders Skonto und Steuerschlüssel, bevor Sie ihn verarbeiten.
- Der Bereich *Diagnose* unten im Tool zeigt alle Abrufe an DATEVconnect und die gelesenen
  Textzeilen des Avis. Er hilft, wenn ein Avis nicht erkannt wird.

## Eingebettete Fremdkomponenten
Die Datei enthält zwei Fremdkomponenten. Sie stehen unter ihren eigenen Lizenzen, nicht unter der
MIT-Lizenz dieses Repositorys:

- **pdf.js 3.11.174** von der Mozilla Foundation, unverändert,
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Das Tool nutzt pdf.js nur zum
  Lesen der Textebene. Die Ausführung von Code aus Schriftdaten ist abgeschaltet
  (`isEvalSupported: false`).
- **Schrift Figtree** von The Figtree Project Authors,
  [SIL Open Font License 1.1](https://openfontlicense.org).

Voraussetzungen, Datenschutz und Nutzungsbedingungen: siehe [README im Hauptverzeichnis](../../README.md).
