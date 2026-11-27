---
title: "Vom CERT-Bund-WID zum Ticket: Schwachstellenmeldungen automatisch aufbereiten"
date: 2026-11-27 13:00:00 +0100
categories: [Security]
tags: [vulnerability management, cert-bund, open source]
toc: true
---

Mit KI werden Schwachstellen schneller gefunden als je zuvor. Angreifer profitieren davon genauso wie Forschende, und die Zeit zwischen Veröffentlichung und Ausnutzung wird kürzer. Verteidiger müssen deshalb ebenfalls schneller reagieren. Das gelingt nicht mit mehr Überstunden, sondern mit effizienteren Prozessen. Wer Zeit mit Routinearbeit verbringt, hat weniger Zeit für die eigentliche Entscheidung: Wie kritisch ist das für uns, und was tun wir jetzt?

Ein gutes Beispiel für solche Routinearbeit: Der Warn- und Informationsdienst (WID) des CERT-Bund veröffentlicht laufend Sicherheitsmeldungen zu Schwachstellen in gängiger Software. Wer im Schwachstellenmanagement arbeitet, kennt den nächsten Schritt: Meldung lesen, CVEs heraussuchen, prüfen, ob die Lücke schon ausgenutzt wird, und daraus ein Ticket schreiben. Das ist jedes Mal fast dieselbe Arbeit. Deshalb habe ich dafür ein kleines Werkzeug gebaut: den [WID Ticket Generator](https://github.com/HackLikeDemons/cert-bund-wid-ticket).

## Was das Tool macht

Man gibt die ID einer WID-Meldung ein und bekommt einen fertigen Ticket-Text, den man in sein Ticketsystem kopieren kann. Grundlage ist die maschinenlesbare Fassung der Meldung im CSAF-2.0-Format, die das BSI öffentlich (TLP:WHITE) bereitstellt.

![WID Ticket Generator: Einschätzung „ERHÖHT – Exploit-Code öffentlich“, Übersicht mit KEV, EPSS und CVEs sowie der fertige Ticket-Text für eine Linux-Kernel-Sammelmeldung](/assets/img/wid_ticket_generator.webp)

Allein mit der BSI-Meldung weiß man aber noch nicht, wie dringend das Problem ist. Deshalb ergänzt das Tool die Meldung um drei weitere öffentliche Quellen:

- **CISA KEV**: Steht die CVE im Katalog der bekannt ausgenutzten Schwachstellen?
- **FIRST EPSS**: Wie wahrscheinlich ist eine Ausnutzung in den nächsten 30 Tagen?
- **CVE.org**: CWE, CVSS als Fallback und die SSVC-Einschätzung der CISA, etwa ob ein Proof of Concept öffentlich ist.

Keine dieser Quellen braucht einen API-Key, und übertragen werden nur öffentliche CVE-Kennungen.

## Die Einschätzung ganz oben

Das Wichtigste steht am Anfang des Tickets, nämlich ob es Hinweise auf eine Ausnutzung gibt:

| Einschätzung | Wann |
|---|---|
| DRINGEND | in CISA KEV oder laut CISA aktiv ausgenutzt |
| ERHÖHT | EPSS ≥ 10 % oder öffentlicher Exploit-Code |
| NORMAL | keiner dieser Hinweise |
| NICHT BEWERTET | keine Quelle verfügbar |

Wenn eine Quelle nicht erreichbar war, wird das Ticket trotzdem erstellt. Es enthält dann einen deutlichen Hinweis darauf. Ein „NORMAL“, das nur deshalb zustande kommt, weil der KEV-Abruf fehlgeschlagen ist, wäre gefährlicher als gar keine Einschätzung.

## Sammelmeldungen bändigen

Eine Herausforderung waren Sammelmeldungen, zum Beispiel zum Linux-Kernel. Sie enthalten manchmal Hunderte CVEs und über tausend Referenzen. Ein Ticket mit allen Einträgen liest niemand. Ab einer einstellbaren Schwelle zeigt das Tool deshalb nur die zehn wichtigsten CVEs, sortiert nach KEV, SSVC, Exploit-Referenzen, CVSS und EPSS, und gibt für jede an, warum sie ausgewählt wurde. Gleichartige Referenzen wie 370 SUSE-Updates werden zusammengefasst. Mit einem Klick lassen sich trotzdem alle CVEs kopieren.

## Betrieb

Der Generator ist eine kleine Flask-Anwendung und läuft per `docker compose up -d --build` im Container, als unprivilegierter Benutzer und mit schreibgeschütztem Dateisystem. Den Aufbau des Tickets legt eine Jinja-Vorlage fest. Sie lässt sich per Volume ersetzen, ohne das Image neu zu bauen. Golden-Tests vergleichen die komplette Ausgabe mit Referenztickets, sodass Änderungen an der Logik nicht unbemerkt das Format verändern.

Eine eigene Anmeldung gibt es bewusst nicht. Das Tool ist für das interne Netz gedacht. Wer es weiter öffnen will, sollte einen Reverse-Proxy mit TLS und Authentisierung davorschalten.

## Fazit

Das Projekt ist klein, spart aber bei jeder Meldung ein paar Minuten Recherche. Vor allem sehen die Tickets dadurch immer gleich aus, und die Frage „Wird das schon ausgenutzt?“ ist von Anfang an beantwortet. Wenn Schwachstellen im KI-Tempo gefunden werden, zählt genau diese Zeit. Der Code steht unter [github.com/HackLikeDemons/cert-bund-wid-ticket](https://github.com/HackLikeDemons/cert-bund-wid-ticket). Feedback und Pull Requests sind willkommen.

*Hinweis: Das Projekt ist kein offizielles Werkzeug des BSI oder des CERT-Bund.*
