# Datenschutzerklärung – ValutaCheck

*Stand: Dezember 2026 (App-Version 4.11)*

**Verantwortlich:** Kai Dlugosch, Pestalozzistraße 55, 08412 Werdau, Deutschland, E-Mail: info@valutacheck.app, Telefon: +49 15679 848149

## Kurzfassung
Die App erhebt, speichert und übermittelt **keine personenbezogenen Daten** an den Entwickler. Sie enthält keine Werbung, kein Tracking, keine Analyse-Dienste und keine Konten.

## Daten auf dem Gerät
Einstellungen (ausgewählte Währungen, Farben einschließlich Widget-Farben, Sprache, Schnellwahl-Werte, selbst angelegte eigene Währungen mit Name und Kurs), Kursalarme, zuletzt geladene Wechselkurse, gespeicherte Kursverläufe und ein optional selbst ausgewähltes Hintergrundfoto werden ausschließlich lokal im App-Speicher des Geräts abgelegt. Sie werden **nicht** in die Android-Cloud-Sicherung (Google Drive) aufgenommen und nicht auf ein neues Gerät übertragen. Beim Deinstallieren der App werden sie gelöscht.

Die App enthält außerdem fertige Startkurse für die Charts (Wechselkurse der vergangenen Jahre aus öffentlichen Quellen). Sie gehören zur App-Datei; dafür wird keine Verbindung aufgebaut und es werden keine Daten verarbeitet.

Das Foto wird über die Android-Fotoauswahl gewählt; die App erhält keinen Zugriff auf andere Bilder. Es wird verkleinert in den App-Speicher kopiert.

## Bild-Export
Im Chart und im Kursvergleich kann ein Bild erstellt werden. Es wird nur dann
- über das Android-Teilen-Menü an eine App deiner Wahl übergeben (vorher kurz im App-Cache abgelegt) oder
- in die Galerie (Ordner „Pictures/ValutaCheck“) gespeichert,

wenn du das ausdrücklich auswählst. Was die gewählte App mit dem Bild macht, liegt außerhalb von ValutaCheck.

## Abruf von Wechselkursen
Um aktuelle und historische Kurse anzuzeigen, ruft die App öffentlich zugängliche Dateien bzw. Schnittstellen folgender Anbieter ab:

- jsDelivr CDN und Cloudflare Pages (fawazahmed0 exchange-api)
- ExchangeRate-API (open.er-api.com) – nur als Ausweichquelle
- Frankfurter (api.frankfurter.dev / api.frankfurter.app) – Referenzkurse der Europäischen Zentralbank; nur wenn als Kursquelle gewählt auch die über Frankfurter bereitgestellten Kurse von CFETS (China), FBIL (Indien) und Bank of Thailand
- Nationalbank der Republik Belarus (api.nbrb.by) – nur wenn in den Einstellungen als Kursquelle gewählt. Ältere Kursverläufe (vor März 2024) von Währungen ohne EZB-Kurs, z. B. RUB, UAH oder KZT, sind seit Version 4.11 in der App mitgeliefert (amtliche Kurse der Nationalbank); dafür wird kein Server in Belarus mehr kontaktiert.
- CoinGecko (api.coingecko.com) – aktuelle Kryptokurse, höchstens alle 10 Minuten
- Binance (data-api.binance.vision, api.binance.com) und Kraken (api.kraken.com) – Kursverlauf von Kryptowährungen; Binance außerdem als Ausweichquelle für aktuelle Kryptokurse
- nur wenn in den Einstellungen als Kursquelle gewählt: die Server der jeweiligen Notenbank (EZB, Bank of Russia, NBP, NBU, ČNB, BNR, TCMB, NBK, NBG, CBU, CBAR, BNM, NBKR, Bank of Canada, Bank of Israel, Bank Negara Malaysia, Reserve Bank of Australia, Bank Indonesia)

Dabei werden technisch bedingt die **IP-Adresse** und übliche Verbindungsdaten (z. B. Zeitpunkt, Kennung „ValutaCheck-Android“ im User-Agent) an den jeweiligen Server übertragen. Es werden keine Kennungen, keine Standortdaten und keine Inhalte der App mitgesendet. Alle Verbindungen sind verschlüsselt (HTTPS). Für die Verarbeitung durch diese Anbieter gelten deren eigene Datenschutzbestimmungen. Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO (Bereitstellung der Kernfunktion).

**Server außerhalb der EU:** Einige Anbieter betreiben ihre Server außerhalb der Europäischen Union. Übersicht:

| Dienst | Land der Server bzw. des Betreibers | Wann |
|---|---|---|
| jsDelivr / Cloudflare Pages (Wechselkurse) | USA (weltweites Netz) | immer |
| ExchangeRate-API (Ausweichquelle) | USA (Amazon Web Services) | nur bei Ausfall |
| Frankfurter / EZB-Referenzkurse (auch CFETS, FBIL, Bank of Thailand) | Standort nicht veröffentlicht | als Kursquelle oder Chart |
| Nationalbank Belarus | Belarus | nur wenn gewählt |
| CoinGecko (Kryptokurse) | Singapur (Server über Cloudflare, USA) | immer bei Krypto |
| Binance (Krypto-Verlauf, Ausweichquelle) | USA (Amazon Web Services) | Krypto-Charts |
| Kraken (Krypto-Verlauf) | USA | Krypto-Charts |
| GitHub (Update-Prüfung, nur GitHub-Version) | USA | beim Öffnen der App, höchstens alle 15 Min. |
| EZB, NBP, ČNB, BNR | EU | nur wenn gewählt |
| Bank of Russia, NBU, TCMB, NBK, NBG, CBU, CBAR, BNM (Moldau), NBKR | Russland, Ukraine, Türkei, Kasachstan, Georgien, Usbekistan, Aserbaidschan, Moldau, Kirgisistan | nur wenn gewählt |
| Bank of Canada, Bank of Israel, Bank Negara Malaysia, RBA, Bank Indonesia | Kanada, Israel, Malaysia, Australien, Indonesien | nur wenn gewählt |

Weltweite Netze wie Cloudflare und jsDelivr liefern die Daten oft von Servern in deiner Nähe, auch in der EU. Für einige dieser Länder gibt es keinen Angemessenheitsbeschluss der EU-Kommission (u. a. Russland, Belarus, Türkei). Die App baut die Verbindung direkt von deinem Gerät auf; übertragen werden nur IP-Adresse und Verbindungsdaten. Notenbank-Server werden nur kontaktiert, wenn du die jeweilige Notenbank als Kursquelle auswählst.

## Update-Prüfung (nur Version außerhalb von Google Play)
Die direkt installierte Version fragt beim Öffnen der App, höchstens alle 15 Minuten, und wenn du auf die Update-Karte tippst, bei GitHub (api.github.com, GitHub Inc., USA) nach, ob eine neuere Version veröffentlicht wurde. Übertragen werden dabei nur die IP-Adresse und die Verbindungsdaten, keine Kennungen oder App-Inhalte. Rechtsgrundlage: Art. 6 Abs. 1 lit. f DSGVO (berechtigtes Interesse, auf Sicherheits- und Fehlerbehebungen hinzuweisen). Die Google-Play-Version führt diese Prüfung nicht durch.

Tippst du auf die Update-Karte, lädt die App die neue Version (APK-Datei) direkt von GitHub (github.com und der Dateiserver von GitHub, GitHub Inc., USA) in ihren eigenen Zwischenspeicher und öffnet dann das Installationsfenster von Android. Übertragen werden dabei ebenfalls nur IP-Adresse und Verbindungsdaten. Die Datei wird nach dem Update automatisch gelöscht.

## Startbildschirm-Widgets
Wenn du ein Widget auf dem Startbildschirm platzierst, lädt die App die Kurse etwa alle 30 Minuten neu, solange das Gerät aktiv ist. Dabei gelten dieselben Angaben wie oben.

## Kursalarme
Kursalarme (Währungspaar, Bedingung, Zielwert und die zuletzt geprüften Kurse des Paares, auch mehrere pro Paar) werden nur auf dem Gerät gespeichert. Solange mindestens ein Alarm aktiv ist, lädt die App etwa alle 30 Minuten im Hintergrund die Kurse (Android kann das im Stromsparmodus verschieben) und prüft die Alarme auf dem Gerät. Dabei werden dieselben Server wie oben abgerufen; es werden keine Alarme, Zielwerte oder Kennungen an einen Server gesendet. Die Benachrichtigung erzeugt Android lokal auf dem Gerät, es wird kein Push-Dienst verwendet.

## Berechtigungen
- **Internet** und **Netzwerkstatus** – zum Laden der Kurse und um große Downloads nur im WLAN zu starten
- **Benachrichtigungen** – nur für Kursalarme; ab Android 13 fragt die App beim ersten gespeicherten Alarm nach der Erlaubnis
- **Nach dem Neustart ausführen** – damit die Prüfung der Kursalarme nach einem Neustart des Handys weiterläuft
- **Apps installieren** (nur Version außerhalb von Google Play) – um ein Update, das du antippst, selbst zu installieren. Android fragt dafür einmalig nach der Erlaubnis „Unbekannte Apps installieren“
- **Speicher schreiben** – nur unter Android 8 und 9 und nur, wenn du ein Chart- oder Vergleichsbild in die Galerie speicherst (ab Android 10 ohne Berechtigung)

## Freiwillige Spende (nur Version außerhalb von Google Play)
Die App zeigt eine Bitcoin-Adresse an. Eine Spende erfolgt ausschließlich außerhalb der App über eine Wallet deiner Wahl; die App selbst verarbeitet keine Zahlungsdaten.

## Kontakt per E-Mail
Wenn du mir eine E-Mail schreibst, verarbeite ich deine E-Mail-Adresse und den Inhalt nur, um deine Anfrage zu beantworten (Art. 6 Abs. 1 lit. f DSGVO, berechtigtes Interesse an der Beantwortung). Die E-Mails liegen bei meinem E-Mail-Anbieter (Strato GmbH, Berlin), der sie in meinem Auftrag speichert. Ich lösche sie, sobald die Anfrage erledigt ist, soweit keine gesetzliche Aufbewahrungspflicht besteht.

## Speicherdauer
Daten auf dem Gerät bleiben gespeichert, bis du sie in der App änderst, die App-Daten löschst oder die App deinstallierst. Wie lange die Kursanbieter Verbindungsdaten speichern, regeln deren Datenschutzbestimmungen.

## Bezug der App
Beim Herunterladen über Google Play (Google Ireland Limited) oder GitHub (GitHub Inc., USA) verarbeiten diese Anbieter eigene Daten nach ihren Datenschutzbestimmungen.

## Pflicht zur Bereitstellung
Du musst keine Daten bereitstellen. Ohne Verbindung zu den Kursservern (und damit ohne Übertragung der IP-Adresse) kann die App aber keine neuen Kurse laden; mit gespeicherten Kursen funktioniert sie offline weiter. Es gibt keine automatisierte Entscheidungsfindung und kein Profiling.

## Deine Rechte
Du hast das Recht auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16), Löschung (Art. 17), Einschränkung der Verarbeitung (Art. 18) und Datenübertragbarkeit (Art. 20). Du kannst dich bei einer Datenschutz-Aufsichtsbehörde beschweren (Art. 77), zum Beispiel bei der Sächsischen Datenschutz- und Transparenzbeauftragten. Da ich über die App keine personenbezogenen Daten erhalte, betrifft das in der Praxis vor allem E-Mails an mich.

**Widerspruchsrecht (Art. 21 DSGVO):** Soweit eine Verarbeitung auf Art. 6 Abs. 1 lit. f DSGVO beruht, kannst du ihr jederzeit aus Gründen widersprechen, die sich aus deiner besonderen Situation ergeben. Eine formlose Nachricht an die oben genannte Adresse genügt.

---

# Privacy Policy – ValutaCheck

*Last updated: December 2026 (app version 4.11)*

**Controller:** Kai Dlugosch, Pestalozzistraße 55, 08412 Werdau, Germany, e-mail: info@valutacheck.app, phone: +49 15679 848149

The app does **not collect, store or transmit any personal data** to the developer. It contains no ads, no tracking, no analytics and no accounts.

**On-device data:** settings (including widget colours and custom currencies you create, with name and rate), rate alerts, the last loaded exchange rates, stored rate history and an optionally selected background photo are stored only locally on the device. They are excluded from Android cloud backup and device-to-device transfer and are deleted when the app is uninstalled. The app also ships with ready-made start rates for the charts (exchange rates of past years from public sources). They are part of the app file; no connection is made and no data is processed for them.

**Image export:** a chart or comparison image is only shared via the Android share menu or saved to the gallery (Pictures/ValutaCheck) when you choose to.

**Exchange-rate requests:** to show current and historical rates, the app requests public data from jsDelivr / Cloudflare Pages (fawazahmed0 exchange-api), ExchangeRate-API (open.er-api.com, fallback only), Frankfurter (ECB reference rates), the National Bank of the Republic of Belarus (api.nbrb.by, only if selected as rate source; older rate history before March 2024 for currencies without an ECB rate, e.g. RUB, UAH or KZT, has been bundled with the app since version 4.11, so no server in Belarus is contacted for it), CoinGecko (crypto prices, at most every 10 minutes), Binance and Kraken (crypto price history; Binance also as fallback for crypto prices) and, only if selected as rate source, the servers of the chosen central bank (ECB, Bank of Russia, NBP, NBU, ČNB, BNR, TCMB, NBK, NBG, CBU, CBAR, BNM, NBKR, Bank of Canada, Bank of Israel, Bank Negara Malaysia, Reserve Bank of Australia, Bank Indonesia) or, for CFETS (China), FBIL (India) and the Bank of Thailand, Frankfurter (api.frankfurter.dev). For technical reasons, these servers receive your IP address and standard connection data. No identifiers, location data or app content are sent. All connections use HTTPS. The providers' own privacy policies apply. Legal basis: Art. 6(1)(f) GDPR.

**Update check (version outside Google Play only):** the directly installed version asks GitHub (api.github.com, GitHub Inc., USA) when the app is opened, at most every 15 minutes, and when you tap the update card, whether a newer version has been published. Only your IP address and standard connection data are transmitted, no identifiers or app content. Legal basis: Art. 6(1)(f) GDPR. The Google Play version does not perform this check. If you tap the update card, the app downloads the new version (APK file) directly from GitHub (github.com and GitHub's file server, GitHub Inc., USA) into its own cache and then opens the Android installer; again only your IP address and connection data are transmitted. The file is deleted automatically after the update.

**Servers outside the EU:** some providers operate servers outside the European Union. Overview:

| Service | Country of servers or operator | When |
|---|---|---|
| jsDelivr / Cloudflare Pages (exchange rates) | USA (global network) | always |
| ExchangeRate-API (fallback) | USA (Amazon Web Services) | only on outage |
| Frankfurter / ECB reference rates (also CFETS, FBIL, Bank of Thailand) | location not published | as rate source or chart |
| National Bank of Belarus | Belarus | only if selected |
| CoinGecko (crypto prices) | Singapore (servers via Cloudflare, USA) | always for crypto |
| Binance (crypto history, fallback) | USA (Amazon Web Services) | crypto charts |
| Kraken (crypto history) | USA | crypto charts |
| GitHub (update check, GitHub version only) | USA | when the app is opened, at most every 15 min |
| ECB, NBP, ČNB, BNR | EU | only if selected |
| Bank of Russia, NBU, TCMB, NBK, NBG, CBU, CBAR, BNM (Moldova), NBKR | Russia, Ukraine, Turkey, Kazakhstan, Georgia, Uzbekistan, Azerbaijan, Moldova, Kyrgyzstan | only if selected |
| Bank of Canada, Bank of Israel, Bank Negara Malaysia, RBA, Bank Indonesia | Canada, Israel, Malaysia, Australia, Indonesia | only if selected |

Global networks such as Cloudflare and jsDelivr often serve data from servers near you, including in the EU. Some of these countries have no EU adequacy decision (e.g. Russia, Belarus, Turkey). The connection is made directly from your device; only your IP address and connection data are transmitted. Central bank servers are only contacted if you select that central bank as rate source.

**Widgets:** home-screen widgets reload rates about every 30 minutes while the device is active.

**Rate alerts:** rate alerts (currency pair, condition, target value and the pair's last checked rates; several per pair possible) are stored only on the device. While at least one alert is active, the app reloads rates in the background about every 30 minutes (Android may delay this in battery saver mode) and checks the alerts on the device. The same servers as above are contacted; no alerts, target values or identifiers are sent to any server. Notifications are created locally by Android; no push service is used.

**Permissions:** Internet and network state; notifications (rate alerts only; on Android 13+ the app asks when you save your first alert); run at startup (so rate alerts keep being checked after a restart); install apps (non-Google-Play version only, to install an update you tap; Android asks once for "Install unknown apps"); write storage only on Android 8/9 when saving a chart or comparison image.

**Voluntary donation (non-Google-Play version only):** the app displays a Bitcoin address. Any donation happens outside the app in a wallet of your choice; the app processes no payment data.

**Contact by e-mail:** if you e-mail me, I process your e-mail address and the content only to answer your request (Art. 6(1)(f) GDPR, legitimate interest in replying). The e-mails are stored by my e-mail provider (Strato GmbH, Berlin) on my behalf. I delete them once the request has been dealt with, unless a statutory retention obligation applies.

**Storage period:** on-device data remains stored until you change it in the app, clear the app data or uninstall the app. How long the rate providers keep connection data is governed by their privacy policies.

**Getting the app:** when you download the app via Google Play (Google Ireland Limited) or GitHub (GitHub Inc., USA), these providers process their own data under their privacy policies.

**Obligation to provide data:** you are not obliged to provide any data. Without connecting to the rate servers (and thus without transmitting your IP address) the app cannot load new rates; with stored rates it keeps working offline. There is no automated decision-making or profiling.

**Your rights:** you have the right of access (Art. 15 GDPR), rectification (Art. 16), erasure (Art. 17), restriction of processing (Art. 18) and data portability (Art. 20). You may lodge a complaint with a data protection supervisory authority (Art. 77), for example the Saxon Data Protection and Transparency Commissioner. As I receive no personal data through the app, in practice this mainly concerns e-mails sent to me.

**Right to object (Art. 21 GDPR):** where processing is based on Art. 6(1)(f) GDPR, you may object to it at any time on grounds relating to your particular situation. An informal message to the address above is sufficient.

**Contact:** see controller above.
