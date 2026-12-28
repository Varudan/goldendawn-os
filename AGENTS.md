# GoldenDawn OS – Projektanweisungen

## Geltungsbereich

Diese Datei gilt für das gesamte Repository. Eine tiefer liegende `AGENTS.md`
darf für ihren Verzeichnisbereich ergänzende oder speziellere Regeln definieren.

## Projektziel

GoldenDawn OS ist die Jan & Arisa Lichtwaldzentrale: ein persönliches Dashboard
für Lernen, Projekte, Prompt Engineering, Automatisierung, Reflexion und
Fortschritt sowie ein professionelles Portfolio-Projekt für ein späteres
Multi-Agenten-System.

Das System wird schrittweise von einem lokalen, stabilen MVP zu einer modularen
AI-Operations-Zentrale erweitert. Persönliche Nutzbarkeit, nachvollziehbare
Architekturentscheidungen, Sicherheit und Portfolio-Tauglichkeit sind
gleichwertige Ziele.

## Aktuelle Projektphase

**Stand 25.12.2026 · Letztes Release v0.2.2 · v0.3.0 in Entwicklung.**
Technische Basis ist [PR #77](https://github.com/Varudan/goldendawn-os/pull/77)
auf `main` (`ac1b807`). Die [Roadmap](docs/roadmap.md#weg-zu-v030) zeigt
die offenen Schritte. Die [Nachweise](CHANGELOG.md#nachweise-bis-pr-77)
gelten für die dort bezeichneten Fassungen.

- Der lokale Gateway-/SyncAgent-Pfad beantwortet den synthetischen
  `syncTest`. Der Browsertransport ist isoliert implementiert. Das Dashboard
  bleibt lokal und ist nicht mit dem Agenten verbunden.
- Diagnoseadapter und CI-Gruppierung sind übernommen. Die Ubuntu-CI für PR #77
  und die eigene CI für den Squash-Commit sind abgeschlossen. Kontrolle,
  Startsperren-Owner, Host, Session und Supervision sind implementiert und
  mit simulierten Effekten geprüft. Reale Windows-/CDP-Fähigkeiten sind offen.
- Als Nächstes steht die Vorbereitung der getrennt zu erlaubenden
  Fähigkeitsprüfung an. [Session](docs/node-cdp-operator-session.md) und
  [Supervision](docs/node-cdp-operator-supervision.md) beschreiben den
  Bedienweg. Eine Übernahme belegt keinen Ressourcenabschluss.
- [ADR 0041](docs/decisions/0041-isolated-local-same-origin-sync-test.md)
  ist angenommen und auf Dokumentebene geprüft. Isolierte Prüfansicht,
  Asset-Serving und Same-Origin-Profil fehlen. Umsetzung, Prüfungen und
  Anwendungskomposition bleiben getrennte Entscheidungen. Ressourcen-FAIL
  oder -UNPROVEN sperrt weitere automatische Produktläufe nach §6.4.
- SAC bleibt aktiv. ADR 0040 bleibt vorgeschlagen. Für die alte Diagnose
  gelten weiterhin `overallGate: FAIL`, `causeStatus: CAUSE_NOT_PROVEN`,
  fehlendes authentisches `A_obs`, `NOT_EVIDENCE` und `runtimeRecord:null`.

## Historische Arbeitsstände

Die folgenden datierten Einträge bis zur verbindlichen Entwicklungsreihenfolge
beschreiben ihren jeweiligen Prüfzeitpunkt. Frühere Angaben zum nächsten
Schritt oder zu damals offenen Reviews sind keine aktuellen Arbeitsaufträge.

### ADR-0041-Annahme des isolierten Same-Origin-syncTest / 2026-10-26

Jan hat am 2026-10-26 (Europe/Berlin) das vollständige Paket
`SO-syncTest-Korrekturentwurf-2026-10-26-v2` ausdrücklich angenommen.
[ADR 0041](docs/decisions/0041-isolated-local-same-origin-sync-test.md)
dokumentiert diese Entscheidung einschließlich Serving-/Assetvertrag,
Transportprofil, Browserbetrieb, Ressourcenabschluss, Startsperre, Zeitregeln,
Produktabnahme und begrenzter Freigabeordnung. Die funktionale Umsetzung fehlt;
der Code verwendet weiterhin den bisherigen Transport-/Gatewaystand.

Ausschließlich für den isolierten lokalen providerfreien Same-Origin-syncTest
unter Windows entfällt das alte Chrome-Gesamt-PASS samt abgeschlossener alter
Ursachenklärung als Voraussetzung der isolierten Produktkomposition und ihrer
gesondert erlaubten Prüfung. Die vorgelagerten Diagnoseanforderungen aus
ADR 0029, der bisherigen Entwicklungsreihenfolge und ADR 0036 werden nur für
diesen Produktumfang durch den engeren angenommenen Browserbetriebs-,
Ressourcen- und Abnahmevertrag ersetzt. Die genaue Wirkung steht in
[ADR 0041, Abschnitt 8](docs/decisions/0041-isolated-local-same-origin-sync-test.md#8-status-und-getrennte-freigabezeitpunkte).

Die Annahme erlaubt keine Umsetzung oder Prüfung. Umsetzung, passende Tests,
erforderliche Fähigkeitsprüfungen und reale Produktprüfung bleiben gesondert
zu beauftragen; Anwendungskomposition ist erst ein möglicher eigener
Entscheidungsslice nach isolierter Ergebnisabnahme. Der geliehene synthetische
Browserdienst und notwendige Beobachtungsfähigkeiten sind für diesen Weg
weder als vorhanden noch praktisch bestätigt nachgewiesen. Ressourcen-FAIL
oder Ressourcen-UNPROVEN sperrt weitere automatische Produktläufe bis zur
gesonderten Klärung und Jans ausdrücklicher Aufhebung nach ADR 0041, Abschnitt 6.4.

Der Re-Review lautet PASS / COMPLETE / annahmereif ausschließlich für die
gebundene v2; F1–F5 sind geschlossen. R1 ist redaktionell klargestellt.
Quellenbindung und Reviewgrenzen stehen im ADR; das PASS gilt nicht für diese
neuen Repositoryfassungen. Nächster Schritt ist deren unabhängiger Dokumentreview.
ADR 0040 bleibt vorgeschlagen; `overallGate: FAIL`,
`causeStatus: CAUSE_NOT_PROVEN`, fehlendes authentisches `A_obs`,
`NOT_EVIDENCE` und `runtimeRecord:null` bleiben unverändert. SAC bleibt aktiviert.
Die folgenden datierten Stände und ihre Nachweise bleiben historisch erhalten;
ältere umfassende Reihenfolgesperren gelten mit dieser eng begrenzten Ausnahme.

### ADR-0039-Annahme und Workflowlimit / 2026-10-04

Jan hat ADR 0039 nach unabhängigem Dokumentreview mit technischem `PASS`
für die sieben gebundenen Vorannahmefassungen ausdrücklich angenommen.
Der Review gilt nicht für diese neue Statusnachführung oder den geänderten
Workflow. Ausschließlich `jobs.adapter.timeout-minutes` steht nun auf `30`;
`verify` und `aggregate` bleiben bei `10`. Die sechs Adaptergruppen, beide
Node-Versionen, Serialität und vollständige Ergebnisaggregation bleiben
unverändert. Der frühere ADR-0038-Implementierungs-Re-Review mit `PASS`
umfasste die alte Workflowdatei; die damaligen lokalen Ergebnisartefakte
sind wegen des neuen Workflowhashes nicht auf den jetzigen CI-Stand übertragbar.

Die tatsächliche Ubuntu-CI-Abnahme auf Node `20.19.0` und `22.12.0`,
Commit dieses Slices und PR stehen aus. `overallGate: FAIL`, `causeStatus:
CAUSE_NOT_PROVEN`, `NOT_EVIDENCE` und `runtimeRecord:null` bleiben
unverändert. Die folgende Vorschlags- und Reviewpassage dokumentiert den
früheren Stand vor Annahme und Workflowänderung.

### ADR-0039-Zeitbudgetvorschlag / 2026-10-04

Der getrennte unabhängige ADR-0038-Implementierungs-Re-Review schloss für die
zwölf exakt gebundenen Dateifassungen technisch mit `PASS`. Diese Fassungen
sind nun im Commit `5f5304e53c0519513f703856c29a7c3a94914fa9` enthalten;
der frühere Review-`FAIL` bleibt historisch. Die tatsächliche Ubuntu-CI-Abnahme
auf Node `20.19.0` und `22.12.0` steht weiterhin aus.

[ADR 0039](docs/decisions/0039-bounded-adapter-ci-job-timeout.md) schlägt
ausschließlich für die zwölf isolierten Adapterjobs ein vorläufiges
30-Minuten-Joblimit vor. `verify` und `aggregate` sollen bei zehn Minuten
bleiben. ADR 0039 ist nicht angenommen; der Workflow bleibt bei zehn Minuten
für alle Jobs. Dokumentreview, Jans Annahme und eine gesonderte
Workflowänderung stehen aus. Der Branch-Push löst nach aktuellem Workflow
keinen CI-Lauf aus; ein PR gegen `main` wurde nicht erstellt.

`overallGate: FAIL`, `causeStatus: CAUSE_NOT_PROVEN`, `NOT_EVIDENCE` und
`runtimeRecord:null` bleiben unverändert. Die folgenden datierten Abschnitte
behalten ihre jeweiligen historischen Prüfstände und Rohbindungen.

### ADR-0038-Lokale Neubindung / 2026-10-03

Die vollständige lokale Selbstprüfung der reparierten ADR-0038-Bytes besteht:
115/115 Infrastrukturtests, 2627/2627 im gesonderten `remaining`-Lauf und
3637/3637 im einmaligen npm-Referenzlauf. Die sechs neuen, nacheinander
abgeschlossenen Gruppen stimmen mit der neuen Referenz in allen 1010
Fallidentitäten und 2322 Obligationen exakt überein; native Abschlüsse,
TAP-Root-Pläne, feste Plan-/Quellbindungen und Cleanup sind bestätigt.
21 eigene Artefaktgegenproben werden abgelehnt, einschließlich der
konsistent neu gehashten Kopie ohne TAP-Root-Plan. Build: 46 Module, Exit 0;
Bundlecheck: Exit 0, driftfrei.

Die Nachweise vom 2026-09-28 und der frühere unabhängige Implementierungsreview
mit `FAIL` bleiben historisch. Diese neue Selbstprüfung ersetzt weder den
noch ausstehenden unabhängigen Re-Review noch die tatsächliche Ubuntu-CI-Abnahme
auf Node `20.19.0` und `22.12.0`. Lokale Windows-/Node-Messungen belegen
keinen Gesamtverbrauch des Runners und keine Einhaltung des unveränderten
Zehn-Minuten-Joblimits. `overallGate: FAIL`, `causeStatus: CAUSE_NOT_PROVEN`,
`NOT_EVIDENCE` und `runtimeRecord:null` bleiben unverändert. Die folgenden
Abschnitte halten ihre jeweiligen historischen Prüfstände fest.
[Neue Rohbelege und Messgrenzen](CHANGELOG.md#adr-0038-lokale-neubindung--2026-10-03).

### ADR-0038-P1-Reparatur / 2026-10-03

Die beiden P1-Befunde des unabhängigen Implementierungsreviews sind eng
repariert. Discovery, Ausführung und Aggregation akzeptieren nur noch den
extern fest gebundenen vollständigen Sollplan-SHA-256
`1ec700dba82e0e93aa60c01968b717434fa22d4dd51e25d3cc4a0da576dc09a6`
samt 1010 Fällen, Gruppenfallzahlen `193/122/222/318/102/53`, 1312
Zusatzvarianten und 2322 Obligationen. Gruppenlogs benötigen jetzt genau einen
TAP-13-Header, einen terminalen Root-Plan und den vollständigen geordneten
Footer; die npm-Referenz bleibt ein getrennter Modus mit positivem, gegebenenfalls
kleinerem Root-Plan.

Die Infrastrukturtests bestehen mit 115/115. Darin bestehen die originale
Planregistrierung, die beiden kausalen L728-Family-/Site-Gegenproben, vollständige
LF-/CRLF- und verschachtelte Referenzlogs sowie eine echte positive
Sechs-Gruppen-Aggregation. Deren eigene Artefaktkopie ohne Root-Plan wird trotz
konsistent nachgezogener Loggröße und Log-SHA vom echten Aggregate-CLI verworfen.

Standardlauf, sechs reale Gruppenläufe, positive Referenzaggregation, Build und
Bundlecheck wurden für diese neuen Bytes nicht erneut ausgeführt. Die Nachweise
vom 2026-09-28 bleiben historisch und werden nicht übertragen; die vollständige
lokale Erfolgsevidenz ist daher noch unvollständig. Unabhängiger Re-Review und
tatsächliche Ubuntu-CI-Abnahme auf Node `20.19.0` und `22.12.0` stehen aus. Es
gab keinen Browser-/Diagnoselauf, Remote-CI- oder Git-Schritt. `overallGate:
FAIL`, `causeStatus: CAUSE_NOT_PROVEN`, `NOT_EVIDENCE` und `runtimeRecord:null`
bleiben unverändert.

### ADR-0038-CI-Testgruppierung / 2026-09-28

Die angenommene ADR-0038-Gruppierung ist implementiert und lokal geprüft: sechs
isolierte CI-Gruppen, weiterhin serielle Tests und vollständige Kopielebenszyklen
innerhalb jeder Gruppe. Der Standardlauf besteht mit 3620/3620 Tests; alle sechs
lokal nacheinander gestarteten Gruppen bestehen und stimmen in sämtlichen Fall-/
Variantenidentitäten mit der 1010-Fall-Referenz überein. Die 98 neuen
Infrastrukturtests, die tatsächliche positive Aggregation, 20 abgelehnte
Artefaktgegenproben, Build mit 46 Modulen und driftfreier Bundlecheck sind belegt.
[Nachweise und Rohbindungen](CHANGELOG.md#adr-0038-ci-testgruppierung--2026-09-28) trennen diese Selbstprüfung von früheren Reviews.

Unabhängiger Implementierungsreview und tatsächliche Ubuntu-CI-Abnahme auf Node `20.19.0` und `22.12.0` stehen aus. Die lokalen Windows-/Node-24-Ergebnisse belegen weder die Einhaltung des unveränderten Zehn-Minuten-Joblimits noch einen Beschleunigungsfaktor. Git-Schritte bleiben vollständig manuell bei Jan; kein PR und kein entfernter CI-Lauf wurden gestartet.

`overallGate: FAIL`, `causeStatus: CAUSE_NOT_PROVEN`, Foundation und Testkopien als `NOT_EVIDENCE` sowie `runtimeRecord:null` bleiben unverändert. Authentisches Runtime-`A_obs` fehlt; Diagnose, Browserkomposition, Browser-E2E, Writer und Persistenz bleiben geschlossen. Windows-Prozessbaumownership, handlegebundene Pfadbereinigung und unabhängige Adapterausgabestille bleiben spätere Runtimeblocker.

Die folgenden Annahme-, Review- und Statuspassagen beschreiben ihre damaligen Slices. Ihre Aussagen zur noch ausstehenden Gruppierung und zur Beschränkung auf statische Prüfungen gelten nicht für diesen gesondert beauftragten Implementierungsslice. Frühere Reviews und Rohhashbindungen werden nicht auf die neuen Bytes übertragen.

### ADR 0038 angenommen / 2026-09-28

[ADR 0038](docs/decisions/0038-isolated-ci-test-grouping-for-diagnostic-adapter.md)
ist seit Jans ausdrücklicher Entscheidung am 2026-09-28 angenommen. Er begrenzt
die CI-Gruppierung auf isolierte Jobs; innerhalb jeder Gruppe bleiben Tests
und vollständige Kopielebenszyklen seriell. Die Gruppierung ist noch nicht
implementiert oder ausgeführt und benötigt einen gesonderten Auftrag.
Der unabhängige Dokumentreview ist laut Jans Bericht mit technischem `PASS`
ohne relevante Befunde abgeschlossen. Seine sieben Vorannahmebindungen und
die getrennte Konfigurationsunsicherheit stehen im [Changelog](CHANGELOG.md#adr-0038-dokumentreview-und-annahme--2026-09-28);
dieses PASS gilt nicht für die neuen vollständigen Bytes der Statusnachführung.
Der aktuelle Slice erlaubt ausschließlich die sieben benannten Dokumentdateien
und statische Verifikation; Tests, Builds und Bundlechecks sind auf Jans
ausdrückliche Vorgabe ausgeschlossen. Commit und Push führt Jan manuell über
VS Code aus; derzeit kein PR. Danach kann die Umsetzung separat beauftragt werden.
Die folgenden gebundenen Vorreviewpassagen und früheren Schrittfolgen bleiben
historisch erhalten, einschließlich der früheren Adapterreviewprovenienz mit
technischem PASS, damaligem INCOMPLETE und Jans Akzeptanz von Blue / Ultra.
Maßgeblich für diesen Slice ist diese Ergänzung. Runtimegrenzen bleiben geschlossen.

### ADR-0036-Adapterfortsetzung / 2026-09-27

Der ausdrücklich beauftragte netzwerkfreie Adapter-/Testslice ist implementiert und frisch selbst geprüft: 1010/1010 Adaptertests, 757/757 Foundationtests, 1767/1767 gemeinsam und 3522/3522 in der seriellen Gesamtsuite. Die Bestandsregressionen bestehen mit 423/423, 466/466 und 735/735; Build: exakt 46 Module; Bundlecheck: Exit 0, driftfrei.

Die Fortsetzung begann am 2026-09-20 und wurde am 2026-09-26 auf erneuten ausdrücklichen Nutzerauftrag wiederaufgenommen. Die letzte erforderliche Prüfung endete 2026-09-26T22:00:20.7800541Z; das Sektionsdatum verwendet Europe/Berlin. Ergebnisse, Reparaturprovenienz und Rohbindungen stehen im [Changelog](CHANGELOG.md#adr-0036-adapterfortsetzung--2026-09-27).

ADR 0035, ADR 0036 und ADR 0037 sowie die geschützte Foundation bleiben unverändert. Foundation und Testkopien bleiben `NOT_EVIDENCE`, die Testfinalisierung liefert `runtimeRecord:null`. Authentisches Runtime-`A_obs`, Diagnoselauf, Browserkomposition, Browser-E2E, Writer und Persistenz sind weder nachgewiesen noch autorisiert. `overallGate: FAIL` und `causeStatus: CAUSE_NOT_PROVEN` bleiben unverändert.

Als Nächstes folgt ausschließlich ein separat zu beauftragender unabhängiger Implementierungsreview mit `gpt-daybreak-blue-latest`, Reasoning `xhigh`; danach entscheidet Jan über den manuellen Commit. Diese Selbstprüfung ist kein unabhängiger Review-PASS. Git-Schritte bleiben manuell bei Jan.

Die folgenden älteren Status-, Freigabe- und Schrittfolgeangaben beschreiben ihre jeweiligen historischen Slices; sie sind keine aktuelle Sperre des jetzt ausdrücklich beauftragten netzwerkfreien Adapter-/Testslices. Ihre Annahme-, Review-, Commitdaten, Rohhashes und technischen Regeln bleiben erhalten. Maßgeblich für den aktuellen Arbeits- und Prüfstand ist dieser Abschnitt; frühere Reviews gelten ausschließlich für ihre damaligen Bytes.

### Aktuelle Arraydescriptor-Korrektur / 2026-09-13

Der vorgeschaltete lokale Vertragsabgleich trägt die Entfernung ausschließlich
der beiden zusätzlichen `lengthDescriptor.writable !== true`-Bedingungen in
`readClosedArray` und `readClosedTargetInfos`. Native Array-Längendescriptoren
mit beiden Writablezuständen erfüllen bei sonst gültigem Profil die
fortgeltende Arraygrammatik. Fremde Eingaben werden weiterhin weder mutiert
noch eingefroren; eingefrorene Eingaben erhalten keine Provenienz.
Der Adapter-Freezevertrag bleibt unverändert.

Der Korrekturimplementierungsbericht nennt erneut ausgeführte 595/595
Basistests vor der Korrektur. Seine abschließenden Ergebnisse sind
757/757 Foundationtests, einschließlich fünf neuer kausaler Mutanten und aller
bestehenden Notification-, Deadline- und Joinnachweise, sowie 2512/2512 Tests
der seriellen Gesamtsuite (`1755 + 757`). Die Regressionen bestehen mit
423/423, 466/466 und 735/735, der Build mit 46 Modulen und der Bundlecheck
driftfrei. Befund, Testmatrix und Rohhashes stehen im
[Changelog](CHANGELOG.md#foundation-arraydescriptor-korrektur--2026-09-13).

Jan übermittelte den unabhängigen Korrekturreview von
`gpt-daybreak-blue-latest`, Reasoning `xhigh`, als Chatbericht: `PASS` ohne
relevante Befunde. Er galt Basis `91eef75adf179de8d32720562ea481bc891319b3`
plus neun damals uncommitteten Rohbytefassungen. Jan übernahm diese danach
unverändert in `8f8150e1426983ef18755a395fdb8d8c99dfc470`; alle neun
Reviewhashes treffen die rohen Commitblobs. Der Review wiederholte nur
757/757, Build mit exakt 46 Modulen und Bundlecheck mit Exit 0 ohne Drift.
Die größeren Suiten stammen ausschließlich aus dem Implementierungsbericht
und nutzten ihre erlaubten bestehenden Loopback-/Testprozessfixtures.
Die historische 595er-Baseline und sechs VM-Gegenproben wurden im
Korrekturreview nicht wiederholt. Seine Bindung gilt weder als auf dem
Korrekturcommit ausgeführter Review noch für die neuen Dokumentbytes.

Der jetzige dokumentarische ADR-0036-Load-/Hashabgleich bindet die korrigierten
Foundation-/Testbytes und die aktive 757er-Suite. ADR 0036 bleibt ausdrücklich
durch Jan `Angenommen – 2026-09-12`; die Hauptteilgleichheit galt historisch
für die damalige Annahmenachführung. Ausgewählte Hauptteilpassagen ändern sich
jetzt ohne neue Annahme oder Architekturentscheidung. Die vollständige
[Review- und Ergebnisprovenienz](CHANGELOG.md#adr-0036-load-hashabgleich-nach-foundationkorrektur--2026-09-13)
trennt historische Reviews, Korrekturreview und eigene Selbstprüfung.
Als Nächstes folgen ausschließlich separat beauftragter unabhängiger
Dokumentreview der acht neuen Rohbytefassungen, bei Erfolg Jans manueller
Dokumentationscommit und erst danach ein neu gebundener, ausdrücklich
beauftragter netzwerkfreier Adapterimplementierungs- und Testslice.
Authentisches `A_obs`, Lauf-, Browser-, E2E-, Writer- und Persistenzfreigaben
fehlen weiterhin; Foundation bleibt `NOT_EVIDENCE`.

### Aktuelle Foundationentscheidung / ADR 0037

Die folgenden Implementierungszahlen, Rohhashes, Reviews und
Statusnachführungen dokumentieren den gebundenen Basisstand vor der
Arraydescriptor-Korrektur; sie werden nicht auf die neuen Bytes übertragen.
Die aktuelle Prüfbindung und nächste Schrittfolge stehen im Abschnitt oben.

Der unabhängige Astra-Review hat die R1–R4-Dokumentkorrektur von ADR 0036
im eng begrenzten Dokumentationsscope mit PASS abgeschlossen. Er gilt nur für
die dort gebundenen Rohbytes, nicht für ausgeführte Adapter-/Testkopiennachweise.
ADR 0036 blieb nach diesem damaligen Review vorgeschlagen und nicht annahmereif. Der unabhängige
dokumentarische Review von ADR 0037 ist ohne Befund mit PASS abgeschlossen;
Jan hat ADR 0037 am 2026-09-08 ausdrücklich angenommen.

[ADR 0037](docs/decisions/0037-browser-sync-transport-diagnostic-foundation-observation-close-notification.md)
entscheidet `D_K4` als gezielte Ergänzung von ADR 0035 und ersetzt keinen ADR
formal. Die implementierte Grenze ergänzt den Effectport um die erforderliche
synchrone Notification `observationClosed()` nach `O0` und vor Cleanup: zwei
getrennte Capabilityrollen, einmaliger Konsum auch nach Exchange-Portschluss,
fail-closed Fehler-/Reentranzbehandlung und unvergrößerter Testexportzugang.
Die netzwerkfreie Foundationanpassung ist mit 595/595 fokussierten Tests
(`Δ = 173` gegenüber der historischen 422er-Basis) geprüft. 27 neue
Notificationmutanten und vier Deadlinevarianten werden erkannt; die 18
Joinfälle sowie das Drei-Microtask-Präfix mit strukturellem Pending-Oracle
bleiben erhalten. Setup und Cleanup zählen am Dequeue-Envelope `get`,
`getPrototypeOf`, `ownKeys` und `getOwnPropertyDescriptor` getrennt bei
`deadline-1`, `deadline` und `deadline+1`: unterhalb ist Reflection erreichbar,
bei Gleichheit und Überschreitung bleiben alle vier Traps null. Die bestehenden
Regressionen bestehen mit 423/423, 466/466 und 735/735 Tests. Die vollständige
serielle Gesamtsuite besteht mit 2350/2350, exakt `1755 + 595`, bei jeweils
0 Fehlschlägen, Cancellations, Skips und Todos. Der Produktions-Build
transformiert exakt 46 Module; `bundle:n8n:check` besteht driftfrei. Der rohe
Schutz-/Hashaudit bestätigt die übrigen 14 gebundenen Dateien gegen Baseline
und HEAD, alle ADRs sowie den unveränderten Evaluationstring und das
Frontendmanifest. Neue Foundation-/Testhashes sind im Changelog dokumentiert.

Der unabhängige Daybreak-xhigh-Implementierungsreview ist mit gebundenem PASS
abgeschlossen. Er galt HEAD `4dc4d6f98e0d4dd0418544b286fd1bb204597f55`
plus neun gehashten uncommitteten Dateien; Jan übernahm diese Bytes unverändert
in `799e23e2f122ec2df3262af28a883616a8120327`. Die neun Berichthashes
stimmen mit den Featurecommit-Blobs überein. Die vorstehenden Regressions-,
Gesamtsuite- und Schutzprüfungen gehören zum ADR-0037-Implementierungsslice;
dieser Dokumentationsslice wiederholt nur die drei im Changelog getrennt
ausgewiesenen Bestandsprüfungen. Die Reviewprovenienz und ihre
Grenzen sind im [Kontext von ADR 0036](docs/decisions/0036-browser-sync-transport-runtime-diagnostic-adapter-boundary.md#kontext)
gebunden; der Review wird nicht rückwirkend auf den Featurecommit oder diesen
Dokumentationsbranch übertragen. Der Foundationabgleich von ADR 0036 gegen
Load-, Rohhash-, Port- und Testverträge ist dokumentiert. Der von Jan als
Chatbericht übermittelte unabhängige Daybreak-Blue-Latest-/xhigh-Dokumentreview
dieses Foundationabgleichs ist mit gebundenem `PASS` ohne Befund abgeschlossen.
Er gilt ausschließlich für die acht im [Changelog](CHANGELOG.md) gebundenen
Vorannahmefassungen, nicht für die vollständigen Hashes dieser Statusnachführung.
Der frühere R1–R4-Review gilt weiterhin nur für seine damaligen Bytes. Jan hat
ADR 0036 anschließend am 2026-09-12 ausdrücklich angenommen. Die Adaptergrenze
ist entschieden; Adapter und Adaptertests sind weder implementiert noch
ausgeführt. Ihr eigener netzwerkfreier Implementierungs- und Testslice benötigt
einen gesonderten Auftrag. Dieser Auftrag endet nach Statusnachführung und
Verifikation; Git-Schritte bleiben manuell bei Jan. Lauf-, Browser-, E2E-,
Writer- und Persistenzfreigaben fehlen weiterhin; ein adapterseitiges `A_obs`
ist nicht nachgewiesen.

Die abgeschlossene Basis `v0.2.0` umfasst:

- die umgesetzte responsive Command-Center-Shell;
- die umgesetzte PromptVault-Modulstruktur und den gemeinsamen
  Storage-Adapter für robuste lokale Speicherung;
- PromptVault als lokal nutzbares MVP-Modul mit Anzeigen, Erstellen,
  Bearbeiten, dauerhaftem Löschen, lokaler Textsuche, Kategorie-Filtern,
  persistenten Favoriten, unveränderlicher Versionierung und
  Wiederherstellung als neue Version.

`v0.2.0` ist abgeschlossen, mit den relevanten automatisierten Tests sowie dem
Produktions-Build geprüft und als Tag `v0.2.0` mit dem zugehörigen GitHub
Release veröffentlicht. Git-Aktionen für zukünftige Releases bleiben
vollständig manuell bei Jan. Der Meilenstein
`v0.2.1 – LearningHub Local MVP` ist vollständig abgeschlossen, mit 552/552
automatisierten Tests und einem erfolgreichen Produktions-Build geprüft und am
`2026-07-25` als annotierter Tag `v0.2.1` mit zugehörigem GitHub Release
veröffentlicht. Schema 2, lokale
Inhaltsservices und Persistenz sowie `LearningHubController` und die lokale
Inhaltsoberfläche für Module, Kapitel und LearningNodes sind umgesetzt. Der
getrennte Fortschrittsvertrag, seine Persistenz und Projektion sowie die
bedienbare Oberfläche für Kapitelabschluss und Modulfortschritt sind ebenfalls
umgesetzt. Der getrennte LearningArtifact-Vertrag, seine private lokale
Persistenz und sein referenzprüfender Service sind über den vorhandenen
`LearningHubController` und die `LearningHubView` als lokale Notizen und
Zusammenfassungen bedienbar. Die getrennte lokale LearningTest-Foundation aus
Testbank, append-only Attempts, reiner deterministischer Engine und
referenzprüfendem Service ist ebenfalls umgesetzt und über den vorhandenen
Controller und die View als sichtbarer `Lokaler Mock-Test` mit
Fragenverwaltung, Testdurchführung, Ergebnis und Versuchshistorie bedienbar.
Der Mock-Test verwendet weder KI noch externe Kommunikation. GoldenDawn OS ist
seit dem `2026-07-25` als öffentlich sichtbares Portfolio-Repository ohne
Open-Source-Lizenz verfügbar. `v0.2.2 – LichtwaldLog Local MVP` wurde am
`2026-07-26` begonnen und ist vollständig abgeschlossen sowie geprüft.
Implementiert sind die LichtwaldLog-Contract-Foundation
mit Schema-1-Vertrag, reinem Validator, synthetischen Contract-Tests und ADR
0013, die private Storage-Foundation mit begrenzter
Full-Snapshot-Persistenz und ADR 0014, die Service- und Controller-Foundation,
die isolierte View- und CSS-Foundation sowie die beiden getrennten
Anwendungskompositionen in `src/main.js`. Ausschließlich der private Stack
verwendet den gemeinsamen `StorageAdapter`; die in ADR 0015 festgelegte
synthetische Demo arbeitet über einen eigenen In-Memory-Stack ohne Adapter.
LichtwaldLog ist über die
Navigation mit dem sichtbaren Status `Lokales MVP` erreichbar. Anzeigen,
Erstellen, vollständiges Bearbeiten, dauerhaftes Löschen sowie explizites
Setzen und Entfernen des Fokus sind vollständig über GoldenDawn OS bedienbar.
Der durch `featuredEntryId` autoritativ fokussierte Eintrag wird in Übersicht
und Detail rein durch View und CSS als `Besonderer Lichtwaldmoment`
präsentiert. Dafür werden weder ein zweiter Zustand noch eine zusätzliche API
oder Persistenz eingeführt; die Dashboard-Shell und andere Module bleiben
unverändert.
Die reine lokale Textsuche über Kalenderdatum, Titel, Text und Tags sowie der
exakte Kalenderdatum- und Tagfilter sind ebenfalls implementiert. Alle drei
Kriterien werden ausschließlich aus der flüchtigen Controller-Projektion
abgeleitet, logisch mit AND kombiniert und nicht persistiert.
Die reale Browserprüfung war in einem frischen isolierten temporären
Chrome-Profil auf Desktop mit `1440 × 1000` sowie bei exakt `390 × 844`
erfolgreich. Geprüft wurden der vollständige lokale Navigations-, CRUD-, Fokus-,
Dirty-Guard-, Delete-, Reload-, Such- und Filterfluss einschließlich literalem
Matching, AND-Verknüpfung, Leerzustand und Reset. Tastatur- und Caretfokus,
Live-Regionen, mindestens `44px` hohe Controls, der sichtbare
`3px`-Fokusrahmen und fehlender horizontaler Seitenoverflow wurden bestätigt;
es gab 0 Console-Warnungen oder -Fehler, 0 Runtime-Exceptions, 0 externe
Requests und keine Storage-Schreiboperation durch Suche oder Filter.
Die getrennte synthetische In-Memory-Demo ist als eigener vollständig
bedienbarer Runtime-Stack umgesetzt. Demo-Änderungen bleiben bei Navigation im
selben Dokument erhalten und werden bei Reload oder neuer Komposition auf den
kanonischen Seed zurückgesetzt; der private Browserbestand bleibt davon
unberührt. Die synthetische Herkunft und der Reset bei Reload bleiben auch bei
der Präsentation des besonderen Moments sichtbar. Damit ist `v0.2.2`
vollständig abgeschlossen und geprüft: 374/374 LichtwaldLog-Tests und 933/933
Tests der Gesamtsuite bestehen bei 0 Skips und 0 Todos; der Produktions-Build
transformiert exakt 46 Module. Die Paketversion ist `0.2.2`; `private: true`
bleibt ausschließlich eine Paketmetadatenentscheidung und macht das öffentlich
sichtbare Repository nicht privat. Der annotierte Tag `v0.2.2` und das
zugehörige GitHub Release wurden am `2026-08-02` veröffentlicht; `v0.2.2` ist
das neueste veröffentlichte Release. `v0.3.0 – Local SyncAgent and Transport Foundation`
hat mit der transportneutralen `SyncContract Foundation` begonnen; dieser erste
Slice ist implementiert und bleibt die verbindliche Vertragsgrundlage. Die
darauf aufbauende `SyncService Foundation` ist ebenfalls implementiert. Der
asynchrone Service
erstellt einen kontrollierten `syncTest`-Request, validiert ihn und übergibt ihn
ausschließlich an den injizierten Port `syncTransport.sendSyncRequest`. Nur eine
vollständig validierte, normal korrelierte SyncResponse wird defensiv
projiziert und ausgegeben. Die synchrone transportneutrale
**SyncGateway Request Boundary Foundation** ist ebenfalls implementiert. Sie
begrenzt ausschließlich einen bereits
materialisierten Raw-Body-Wert, parst einen bestandenen String exakt einmal
ohne Reviver, validiert zuerst den unveränderten Parsed-Wert und gibt nur eine
erneut validierte, tief eingefrorene defensive Sechs-Felder-Projektion oder
eine vollständig gültige frühe Gateway-Fehlerresponse aus. Erfolgreiche
Vertragsresponses sind weiterhin auf `dataOrigin: "synthetic"` begrenzt.
Dieser Wert ist nur eine Vertragsklassifikation und kein Herkunfts- oder
Datenschutzbeweis. `v0.2.2` bleibt vollständig lokal. Die Boundary selbst
besitzt weiterhin keinen HTTP-Handler und ist nicht in `src/main.js` komponiert.
Vor der Arraydescriptor-Korrektur galt
`v0.3.0 – in Arbeit – ADR 0035 und das ADR-0037-D_K4-Delta angenommen;
ADR 0036 als nach R1–R4 korrigierte dokumentarische Adaptergrenze
am 2026-09-12 ausdrücklich durch Jan angenommen, K2-Korrektur konstruktiv ausgearbeitet und im
R1–R4-Dokumentreview geprüft; D_K4 netzwerkfrei implementiert und mit 595/595
fokussierten Tests geprüft, unabhängig mit gebundenem PASS geprüft und durch
Jan unverändert committet; ADR-0036-Foundationabgleich dokumentiert,
unabhängiger Dokumentreview mit gebundenem PASS abgeschlossen;
getrennte
Effects-as-Data-Foundation mit zwei erforderlichen Portrollen;
gebundenes Chrome-151-Runtimegate weiterhin FAIL; Ursache CAUSE_NOT_PROVEN;
Adapterimplementierung, Adaptertests und Diagnoselauf
nicht autorisiert`.
ADR 0023 ersetzt ADR 0002 und ADR 0019 und übernimmt deren weiterhin
gültigen Kern: Der `SyncService` bleibt die einzige Kommunikationsschicht des
Browsers, der lokale `SyncAgent` der einzige Einstieg und Router des
Agentensystems, UI und Browser wählen weder Fachagent noch Provider direkt und
Version 1 bleibt auf `SyncAgent`, `DataAgent` und `TestAgent` begrenzt. Das
lokale SyncGateway ist kein vierter Agent. ADR 0020 bleibt angenommen und
implementiert den separat und ausschließlich explizit startbaren Node-HTTP-
Prozess auf `127.0.0.1`. ADR 0021 bleibt ebenfalls angenommen und ergänzt aus
einem unveränderlichen Snapshot der fachlich kanonischen Contract- und
Boundary-Quellen sowie des gepflegten nichtfachlichen Entry ein deterministisch
erzeugtes, direkt bindbares Expression-IIFE mit der exakt eingefrorenen API
`{ createSyncGatewayRequestBoundary }`, ein SHA-256-Integritätsmanifest sowie
Generator-, Check-, Snapshot-/ABA-, Outputpfad-, Paritäts- und Mutationstests.

ADR 0024 ergänzt ADR 0023 und implementiert den vollständig lokalen,
synchronen, modell- und providerfreien `syncTest`-SyncAgent-Kern in
`src/agents/syncAgent.js`. Der Kern ist importinaktiv, besitzt keine Provider-
oder Transportdependency und ist nun ausschließlich über die kontrollierte
ADR-0025-Produktionskomposition mit dem lokalen SyncGateway verbunden; der
Browserpfad bleibt unkomponiert. Seine gezielte Suite besteht mit 103/103
Tests, die
vier kombinierten Sync-Suites mit 245/245 Tests und die vollständige serielle
Suite mit 1315/1315 Tests, jeweils ohne Fehlschlag, Skip oder Todo. Der
Produktions-Build transformiert weiterhin exakt 46 Module und der schreibfreie
n8n-Bundle-Driftcheck besteht.

ADR 0025 ergänzt ADR 0023 und erfüllt das in ADR 0024 verlangte neue
Entscheidungsgate vor der ersten operativen Komposition. Die kontrollierte
Komposition ist nun ausschließlich im bestehenden lokalen Gateway-Prozess
implementiert: `server/startLocalSyncGateway.js` erzeugt genau eine lokale
SyncAgent-Instanz pro HTTP-Server-Factory und injiziert sie als erforderliche
Dependency. Nur die von der Boundary akzeptierte defensive Sechs-Felder-
Requestidentität darf `processSyncRequest` synchron, mit exakt einem Argument
und höchstens einmal erreichen. Das Agentenresultat bleibt unvertrauenswürdig;
nur der exakte ADR-0024-Erfolg darf nach vollständiger Originalprüfung in einen
frischen, erneut validierten und tief eingefrorenen normalen Responsegraphen
projiziert und allein vom Gateway serialisiert werden. Ein exakter Erfolg endet
lokal mit HTTP `200`; beherrschte Agenten-, Projektions- oder terminale Fehler
enden statisch redigiert mit HTTP `500`.

Die fokussierte Local-SyncGateway-Suite besteht nach dieser Komposition mit
67/67 Tests, die kombinierte serielle Suite aus SyncContract, SyncService,
Request Boundary, SyncAgent und Local SyncGateway mit 312/312 Tests und die
vollständige serielle Gesamtsuite mit 1332/1332 Tests. Alle Läufe besitzen 0
Fehlschläge, 0 Skips und 0 Todos. Der Produktions-Build transformiert weiterhin
exakt 46 Browsermodule; der schreibfreie n8n-Bundle-Driftcheck besteht.

Der isolierte BrowserSyncTransport ist nun gemäß ADR 0027 in
`src/transports/browserSyncTransport.js` implementiert. Das Modul exportiert
ausschließlich `createBrowserSyncTransport`; jede Factory liefert eine frische,
gewöhnliche und eingefrorene API exakt mit `{ sendSyncRequest }`. Die
netzwerkfreie, mutationswirksame Unit-Suite liegt getrennt in
`tests/browserSyncTransport.test.js`. Weder `SyncService` noch `src/main.js`
komponieren den Transport, und ein Browser-End-to-End-Fluss existiert weiterhin
nicht. Die fokussierte Suite besteht mit 272/272 Tests, SyncService und
BrowserSyncTransport gemeinsam mit 315/315 Tests, die sechs seriellen
Sync-Suites mit 584/584 Tests und die vollständige serielle Gesamtsuite mit
1604/1604 Tests. Alle Läufe besitzen 0 Fehlschläge, 0 Cancellations, 0 Skips
und 0 Todos. Der Produktions-Build transformiert weiterhin exakt 46 Module;
der schreibfreie n8n-Bundle-Driftcheck besteht.

Phase 0/Tor A wurde eng anhand der tatsächlichen Implementierung erneut
bestätigt: Dieser Slice enthält kein Modell, keine statistische Inferenz,
keinen Provider oder Workflow, keine Credentials oder privaten Inhalts-
Payloads, kein Logging, Storage oder Telemetrie und keine Rechts- oder
Complianceklassifikation. Für Implementierung und Nachweis wurden weder ein
realer Browser noch Netzwerk, Gateway, Cloud, n8n, Provider, Credentials oder
Vault verwendet. Im damaligen ADR-0027-Entscheidungsstand war der nächste
Slice ausschließlich das getrennte, an konkreten Kontext und Versionen
gebundene Runtimegate für CORS/Preflight, PNA/LNA, lokale
Netzwerkberechtigung und Secure Context/Mixed Content. ADR 0035 ersetzt ADR
0034 formal und übernimmt alle nicht ausdrücklich korrigierten Regeln aus ADR
0034, ADR 0033 und ADR 0032. ADR 0034 bleibt mit bytegleichem Hauptteil ab
`## Kontext` als historische Entscheidungsebene erhalten. Der getrennt
autorisierte Effects-as-Data-Foundation-Slice ist nun vollständig
netzwerkfrei implementiert und fokussiert geprüft. ADR 0036 ist als rein
dokumentarische Adaptergrenze am 2026-09-12 ausdrücklich durch Jan angenommen. Seine nach R1–R4 korrigierte
K2-Konstruktion ist über zwei disjunkte Vier-Export-Kopieprofile ausgearbeitet
und im begrenzten R1–R4-Dokumentationsscope geprüft. Die notwendige synchrone
Foundationnotification `effectPort.observationClosed()` unmittelbar nach `O0`
und vor Cleanup ist durch ADR 0037 entschieden, angenommen und netzwerkfrei
implementiert; die fokussierte Suite besteht mit 595/595 Tests. Der gebundene
Implementierungsreview und Jans Featurecommit sind abgeschlossen. Der
unabhängige Dokumentreview des hier dokumentierten Foundationabgleichs ist
mit gebundenem PASS abgeschlossen. Ein eigener netzwerkfreier
Adapterimplementierungs- und Testslice benötigt weiterhin einen gesonderten Auftrag.
Adapterimplementierung, Adaptertests und jeder sichtbare Diagnoselauf bleiben
geschlossen.

ADR 0028 ersetzt ADR 0027 formal, übernimmt dessen beide Korrekturen
vollständig und lässt alle nicht ausdrücklich geänderten ADR-0026-/ADR-0027-
Regeln fortgelten. Die Entscheidung dokumentierte einen bestätigten, damals
noch nicht behobenen Produktfehler: Beide erforderlichen
`validateSyncRequest`-Aufrufe
verwenden live manipulierbare Laufzeitfunktionen, während die bestehende
terminale Transportprüfung Shape, Freeze und Snapshotidentität, aber keine
unabhängigen festen v1-Werte bestätigt. Kontrollierte netzwerkfreie Proben
ließen deshalb vertragswidrige Versionen, Aktionen, Quellen und Request-IDs bis
zu Serialisierung, Controller, Timer und Fetch-Seam gelangen. Die damalige
grüne Suite mit 1604/1604 Tests bewies die Schließung dieser Lücke nicht.

ADR 0028 entscheidet ausschließlich eine private, nicht exportierte feste
v1-Wire-Policy unmittelbar vor `JSON.stringify`. Sie folgt nach dem einmaligen
descriptorbasierten Snapshot, dem frischen internen Graphen, exakt zwei
Contractvalidierungen desselben Graphen vor und nach Deep Freeze und der
bestehenden terminalen Shape-/Freeze-Prüfung. Ein dritter
`validateSyncRequest`-Aufruf und jeder weitere generische oder alternative
Validatorpfad bleiben verboten. Die Policy liest Objektfelder nur aus dem
tief eingefrorenen internen Graphen über bei Modulevaluation erfasste
Intrinsics; daneben verwendet sie ausschließlich die bereits erfasste
primitive Referenzzeit. Sie bestätigt die festen v1-Werte, das geschlossene
Request-ID- und Timestampformat einschließlich echter UTC-Rückprojektion, die
interne 300.000-ms-Zeitkonsistenz sowie exakte normale Frozen-Shapes ohne
`toJSON` und mit leerem Frozen-Payload.

Die private feste v1-Wire-Policy ist nun implementiert und schließt diese
bestätigte Transportlücke unabhängig von den weiterhin erforderlichen zwei
Contractvalidatoraufrufen; der Contractvalidator selbst wurde nicht gehärtet.
Die Policy läuft nach dem bestehenden terminalen Profilguard exakt einmal und
vor Stringify, Encoding, Controller, Timer und Fetch. Die kausale
Mutationsmatrix weist sowohl die Ablehnung mit aktiver Policy als auch den
Fetch-Durchtritt desselben Validatorbypasses bei gezielt neutralisiertem
Policy-Callsite nach. Contract, Exports, API, Seams, Dependencies, Endpoint,
Caps, n8n-Bundle, Manifest und Generator bleiben unverändert. Content-Length-, Response-,
Promise-, Buffer-, Deadline-, Cleanup-, Redaction- und SyncService-Regeln
bleiben unverändert. Ein ungültig profiliertes bereits abgelehntes Fetch-,
Read- oder Cleanup-Promise kann trotz statisch redigiertem Methodenfehler
später einen getrennten hostabhängigen `unhandledrejection`- beziehungsweise
`unhandledRejection`-Kanal mit seinem ursprünglichen Grund auslösen; Eintritt,
Zeitpunkt und Prozessfortsetzung werden nicht behauptet. Same-Realm ist keine
Sandbox.

Die Verifikation besteht mit 423/423 fokussierten Tests, 466/466 Tests von
SyncService und BrowserSyncTransport, 735/735 Tests der sechs seriellen
Sync-Suites und 1755/1755 Tests der vollständigen seriellen Gesamtsuite. Der
ausschließlich aus den Transporttests stammende Zuwachs beträgt `Δ = 151`.
Alle Läufe besitzen 0 Fehlschläge, 0 Cancellations, 0 Skips und 0 Todos. Der
Produktions-Build transformiert weiterhin exakt 46 Module; der schreibfreie
`bundle:n8n:check` besteht driftfrei.

Phase 0/Tor A wurde anhand der tatsächlichen ADR-0028-Implementierung erneut
bestätigt: Es wurden keine Modelle, statistische Inferenz, Provider,
Credentials, privaten Inhalts-Payloads, Logs, Storage oder Telemetrie ergänzt.
Für Implementierung und Nachweis erfolgte kein realer Browser-, externer
Netzwerk-, Gateway-, Cloud-, n8n-, Provider-, Credential- oder Vaultzugriff.
Der Browsertransport bleibt unkomponiert; ein Browser-End-to-End-Fluss wurde
nicht geschaffen.

ADR 0029 ergänzt ADR 0020 und ADR 0028, operationalisiert die fortgeltenden
ADR-0026-/ADR-0027-Runtimeanforderungen und ersetzt keinen ADR. Alle positiven
Pflichtbeobachtungen sind an ein vollständiges unveränderliches Basistupel
`T₀` gebunden. Die beiden Negativvektoren verwenden ausschließlich ihre
geschlossen allowlisteten Tupel `T_origin = T₀ + Δ_origin` und
`T_redirect = T₀ + Δ_redirect`; jede weitere Abweichung bleibt `UNPROVEN` oder
ergibt bei beobachteter Grenzverletzung `FAIL`. Restore auf `T₀` und Cleanup
sind nach jedem Negativvektor getrennt zu bestätigen.

ADR 0029 selbst bleibt ein reiner Dokumentationsslice. In diesem
Entscheidungsslice wurden kein Browser, Gateway, Devserver, Port, realer
Request, Permissionpfad, Harness oder Fixture gestartet oder verändert. Der
danach gesondert autorisierte Runtime-Evidence-Slice ist davon getrennt.

Der einmalige reale Lauf unter `chrome-stable-win-t0-01` verwendete sichtbar
Chrome Stable `151.0.7922.174` unter Windows 11 Home 25H2 Build `26200.9168`,
Node `24.19.0`, die Top-Level-Origin `http://127.0.0.1:5173` und den festen
Gatewayendpoint auf `127.0.0.1:8787`. Im einzigen gestarteten Vektor
`positive-default` wurden genau ein gewöhnlicher `OPTIONS 204`, danach genau
ein vollständig beantworteter `POST 200` und die erwarteten
JavaScript-sichtbaren Responsewerte beobachtet. Das öffentliche
BrowserSyncTransport-Promise wies dennoch statisch redigiert zurück. Der
belegte Ebenenwiderspruch setzt `normalSyntheticTransport` und das Gesamtgate
auf `FAIL`; die nicht beobachtete Korrelation hält den positiven Vektor nach
der geschlossenen Vektorgrammatik `UNPROVEN`. `pnaLnaPermission` bleibt wegen
unbekanntem Zieladressraum `UNPROVEN`. `negative-origin` und `redirect-error`
wurden stopregelkonform nicht ausgeführt und bleiben einschließlich ihrer
Restores `UNPROVEN`. Jan beobachtete keinen Permissiondialog und führte keine
Browserinteraktion aus. Der vollständige Cleanup ist `PASS`; Profil, Harness,
Fragmente und selbst gestartete Prozesse wurden entfernt, die Ports freigegeben
und Repository sowie Vite-Cache auf ihre Baseline bestätigt. Ein Retry ist
nicht autorisiert. Browserkomposition und Browser-End-to-End-`syncTest`
bleiben geschlossen. Der Befund wird nicht rückwirkend neu bewertet; seine
Ursache bleibt `CAUSE_NOT_PROVEN`.

ADR 0030 ergänzt ADR 0028 und ADR 0029, ersetzt keinen ADR und bewertet ADR
0020 ausdrücklich erneut, ohne dessen Produktions-Gateway-Baseline zu ändern.
ADR 0020 sowie ADR 0026 bis ADR 0029 und der historische Evidence-Record
bleiben bytegleich. Der neue Diagnosepfad ist weder vierter ADR-0029-Vektor
noch zusätzliches Gate oder Erweiterung des `BrowserRuntimeEvidenceRecord`.

Die Diagnosebindung lautet ausschließlich `T_replay ≡R T₀` und
`T_diag = T_replay + Δ_observer`. `T_replay` ist eine vollständig neue
Referenzbindung vor dem späteren einzelnen Transportstimulus und kein
observerfreier Kontrolllauf. Neue Run-ID, Messzeit, Repositorycommit und
Wegwerfprofilinstanz werden separat gebunden und sind kein Observerdelta. Die
Relation vergleicht nur tatsächlich persistierte historische Klassifikationen
und aus dem historischen Git-Tree ableitbare Einzelartefakthashes. Jede
fehlende, mehrdeutige oder unerklärte kausal relevante Abweichung hält den
Ursachenstatus `CAUSE_NOT_PROVEN`.

`Δ_observer` ist auf einen exklusiven lokalen Pipe-Controller, genau ein
Top-Level-Target, eine Session, eine geschlossene minimale Target-/Runtime-/
Network-Operations-Allowlist, eine Main-World-Auswertung, eine argumentlose
Factoryerzeugung und einen gültigen synthetischen v1-`syncTest` begrenzt. Der
Observer dokumentiert nur das öffentliche Promise-Settlement und sanitierte
Netzwerkmetadaten als geschlossene primitive Werte. Sourceinstrumentierung,
Composition-Seams, Runtimeoberflächenmutation, Fetch-Interception, Debugger,
Profiler, Tracing, Responsebody-Lesen, freie Rohinspektion, Zusatzrequests und
Observerausgabe während des Laufs bleiben verboten. Absolute
Observerneutralität wird nicht behauptet; `internalStage` und `internalOwner`
bleiben `unknown`.

Der unabhängige `BrowserTransportDiagnosticRecord` besitzt die getrennten
Achsen `observerGate`, fünf geschlossene Findings und ausnahmslos
`causeStatus: CAUSE_NOT_PROVEN`. Er ändert das ADR-0029-`overallGate: FAIL`
nicht. ADR 0030 ist ein reiner Dokumentationsslice und autorisiert weder
Foundationimplementierung noch Diagnoselauf. In diesem inzwischen historischen
Stand sollte als Nächstes ausschließlich die netzwerkfreie Implementierung und
Prüfung der passiven Diagnosefoundation folgen.

ADR 0031 ersetzt ADR 0030 formal und übernimmt sämtliche nicht ausdrücklich
korrigierten Regeln. Der `BrowserTransportDiagnosticRecord` behält
`schemaVersion: 1`, `recordType: browser-transport-diagnostic` und exakt die
20 bestehenden Cleanup-Check-IDs; eine 21. ID wird nicht ergänzt. Zulässig ist
nur die unmittelbare geschlossene Vier-Felder-By-Value-Projektion über die
technisch unvermeidbare flüchtige `Runtime.RemoteObject`-Antworthülle ohne
Handle, Preview, Exceptiondetails, Folgeinspektion oder Rohpersistenz. Die
controllerlokale Observation-Completion-Barriere lautet exakt
`observationClosed := (S && N) || C`; erst nach dem atomaren
Beobachtungsfreeze beginnt Cleanup, dessen endgültiger Status getrennt nach
allen 20 Checks bestimmt wird. Bestätigte Verletzungen behalten
`FAIL`-Präzedenz. ADR 0031 implementiert und autorisiert weiterhin nichts; das
ADR-0029-Gesamtgate bleibt `FAIL` und die Ursache `CAUSE_NOT_PROVEN`.
Der ADR-0027-Entscheidungsstand bleibt als historische Ebene unverändert
dokumentiert.

ADR 0032 ersetzt ADR 0031 formal und übernimmt alle nicht ausdrücklich
korrigierten ADR-0030-/ADR-0031-Regeln. ADR 0030 bleibt historisch durch ADR
0031 ersetzt; ADR 0031 bleibt mit bytegleichem Hauptteil ab `## Kontext` als
historische Entscheidungsebene erhalten. ADR 0032 ist am `2026-09-02`
angenommen, aber weder Diagnosefoundation noch Adapter oder Runtimevorgang sind
implementiert oder autorisiert. Schema 1 bleibt ohne Versionswechsel nur
deshalb exakt fortführbar, weil weder eine Implementierung noch eine konforme
persistierte Instanz existiert. Recordtyp, 17 Rootfelder, sechs CDP-Operationen,
17 Integritätschecks, neun Requestzähler plus Sequenz, zehn
Stages, drei Clock-Domänen, exakt 20 Cleanup-IDs und fünf Findings bleiben
unverändert. Das ADR-0029-Gesamtgate bleibt vor und nach einer Diagnose `FAIL`;
`causeStatus` bleibt ausnahmslos `CAUSE_NOT_PROVEN`.

Der globale Setupcap beträgt getrennt exakt `6.000 ms`
(`setupWindowMilliseconds = 6000`). Vor dem einzigen Sendeversuch gilt exakt:

```text
Cap-/Clock-Fähigkeit validieren und scharf schalten
→ m_setup exakt einmal controller-monoton erfassen
→ t_setup := 0 und Deadline m_setup + 6000 armieren
→ Stage 1 observer-armed setzen
→ Target.getTargets nichtblockierend senden
```

Der konkrete Timer ist damit vor dem Send aktiv. Scheitert die Cap-/Clock-
Fähigkeit, entsteht `V` oder kein gültig gestarteter Diagnoseversuch. Die pure
Foundation erzeugt nur einen nichtblockierenden Command-Intent und besitzt
keine reale Timer- oder Clockfähigkeit. Der Setup führt `Target.getTargets`,
`Target.attachToTarget` und `Network.enable` strikt sequenziell mit höchstens
einem ausstehenden Kommando aus; der globale Cap wird nicht pro Kommando
zurückgesetzt.

Für jede antwortartig eingereihte Nachricht wird beim Dequeue vor jeder
Reflection genau einmal `m_answer` erfasst und roh
`d := m_answer - m_setup` gebildet. Nur `d < 6000` darf synchron und begrenzt
gegen die geschlossene Setupantwort-Grammatik aus ADR 0032 und dem Living
Contract geprüft werden. Bei `d >= 6000` gewinnt der Setupcap und der
Nachrichteninhalt bleibt ungelesen. Eine ungültige, negative, rückläufige oder
werfende Clock sowie jede zweite Abtastung sind verboten; ein bestätigter
Clockverstoß ist `V`. Erst drei eindeutig korrelierte, erfolgreiche und
vollständig validierte Antworten setzen `setupReady`. Bei `Target.getTargets`
werden zunächst alle `page`-Einträge mit exakt gebundener URL unabhängig von
`attached` gezählt; nur bei genau einem Kandidaten wird `attached === false`
geprüft und erst danach dessen `targetId` gebunden. Persistierte Rundung
beeinflusst diese rohe Capentscheidung nie, und späte Antworten werden
verworfen. Eine Antwort gilt nur am verarbeiteten Setupcap oder nach
irreversibler Verbindungsschließung als fehlend; eine leere Queue oder bloßes
Noch-nicht-Eintreffen genügt nicht. Solche fehlenden Antworten sowie eindeutig
terminale, aber nicht erfolgreiche oder nicht eindeutige Setupresultate führen
ohne bestätigten Obserververstoß zu `U` und damit `UNPROVEN/inconclusive`,
nicht zu `FAIL`:

```text
setupClosed       := setupReady || U || V
observationClosed := V || U || C
```

`Runtime.evaluate` darf ausschließlich nach `setupReady` und höchstens einmal
gesendet werden. Erst sein bestätigter Sendeübergang startet das getrennte
6.000-ms-Capturefenster. Ein gültiger Settlementkandidat `S` und ein eindeutig
dem POST zugeordnetes Terminalereignis `N` machen mit `P := S && N` nur die
Produktevidenz vollständig; sie schließen die Beobachtung nicht. Ohne `V`
bleibt das Capture bis zum verarbeiteten `C` vollständig aktiv. Ein bestätigtes
sticky `V` friert sofort fail-closed ein; ansonsten gewinnt bei Gleichzeitigkeit
die controllerlokale Verarbeitungsreihenfolge. Bei `U` bleiben Evaluation,
Factory und Transportstimulus `zero`, bewusst gegatete Downstream-Kommandos
`zero/unproven`, nicht zuverlässig beobachtete Networkcounts `unknown` und die
Sequenz `incomplete`; `captureWindowState` ist `not-started`. Die bereits vor
dem ersten Send gesetzte Stage 1 `observer-armed` bleibt auch nach einem
späteren `U` `observed/match`. Nur die gegateten Stages 2 bis 8 werden
`not-observed/unproven` mit `null` für Timing und `receiptOrder`. Ein
Diagnoseversuch enthält höchstens einen Stimulus, während `PASS` und jeder
nicht-inkonklusive Befund genau einen verlangen.

Bei `U`, `V` oder `C` entsteht zuerst ein frischer tief eingefrorener
Pre-Cleanup-Observation-Snapshot. Danach führt ein getrenntes Cleanup-Ledger
aus dem tatsächlich erreichten partiellen Zustand `Network.disable`,
`Target.detachFromTarget`, Stages 9 und 10 sowie exakt die 20 Cleanupchecks.
Sein eigener Finalisierungscap bleibt exakt `60.000 ms`; offene Checks werden
`unproven`, bestätigte Fehler behalten `FAIL`-Präzedenz. Der Endrecord wird erst
nach Cleanupfinalisierung frisch aus beiden unveränderten Projektionen
zusammengesetzt. Die Abschlussgründe umfassen mindestens `setup-cap`,
`setup-terminal-unproven`, `capture-cap` und `confirmed-violation`.

ADR 0032 bindet außerdem die exakte ebenenlokale 10-ms-Timingfunktion, feste
Stage-/Layer-/Clock-Zuordnungen, rohe Hashdomänen für den späteren einzelnen
Foundationpfad
`scripts/browser/browserSyncTransportRuntimeDiagnosticObserver.js` und den
exakt gesendeten `Runtime.evaluate.params.expression`-String, die geschlossene
verschachtelte Pre-Transport-/Execution-/Settlement-Projektion, descriptor-
basierte Own-Data-Prüfungen der unvertrauenswürdigen CDP-Hüllen sowie eine
totale Replayrelation `adr-0032-causal-replay-v2`. Die Descriptorbeobachtung
bestätigt den unvertrauenswürdigen Eingangsgraphen weder als gewöhnlich oder
Plain Data noch als proxyfrei, parser- oder pipe-authentisch; nur die frisch
vom Controller erzeugte Projektion kann als gewöhnlich und geschlossen
bestätigt werden. Die pure Foundation allein kann kein reales
`observerGate: PASS` belegen. Adapterabhängige Provenienz darf erst aus der
identitätsgebundenen Evidenz des späteren Adapters abgeleitet und nie als
freies Bool übernommen werden. Die Replayrelation vergleicht exakt acht
Artefakte, separat `repository.state` und 50 kausale Kontextwerte, also 59
Vergleiche. Die spätere Foundation darf ausschließlich importinaktive,
netzwerkfreie effects-as-data-Intents und unvertrauenswürdige materialisierte
In-Memory-Beobachtungen verarbeiten; Parser-, Raw-Pipe-, Queue-, Ressourcen-,
Cap-/Timer-, Hashbindungs-, Launcher-, Browser-, Vite-, Gateway- und
Dateisystemadapter bleiben einem eigenen Folge-ADR und einer danach getrennten
netzwerkfreien Implementierung vorbehalten. Erst nach beiden
Implementierungsslices darf ein sichtbarer Diagnoselauf gesondert autorisiert
werden.

ADR 0033 wurde am `2026-09-03` angenommen, ersetzte ADR 0032 formal und
übernahm alle dortigen Regeln, die es nicht ausdrücklich korrigierte. ADR 0032
bleibt mit seinem unveränderten Hauptteil ab `## Kontext` als historische
Entscheidungsebene erhalten. Die damalige Annahme von ADR 0033 implementierte
weder Foundation noch Tests oder Adapter und autorisierte keinen
Diagnoseruntimevorgang. ADR 0029, sein Evidence-Record,
`overallGate: FAIL` und `causeStatus: CAUSE_NOT_PROVEN` bleiben unverändert.

ADR 0034 wurde am `2026-09-04` angenommen und ersetzte ADR 0033 formal. Alle nicht
ausdrücklich korrigierten Regeln aus ADR 0033 und ADR 0032 gelten fort; ADR
0034 ersetzte keinen weiteren ADR. ADR 0033 bleibt mit bytegleichem Hauptteil ab
`## Kontext` als historische Entscheidungsebene erhalten. Schema, einzige
öffentliche API
`createBrowserSyncTransportRuntimeDiagnosticObserver({ effectPort,
runBinding })` und Kardinalitäten bleiben unverändert: `schemaVersion: 1`, 17
Rootfelder der `FoundationProjection`, 59 Replayvergleiche, sieben
Effects-Intents, sechs Protocol Operations, 17 Integrity Checks, zehn Stages,
zehn Capzustände, 20 Cleanupchecks und ein öffentlicher Export.

Der damals angenommene ADR 0034 totalisiert die geschlossenen lokalen Prototyp-,
Frische- und Deep-Freeze-Grammatiken, `printable-ascii-v1`,
`iana-shaped-ascii-time-zone-v1`, Core-SemVer sowie die privaten I1–I8-,
Replay-, Observerfeld-, Protocol-Operation-, Integrity-, Stage-, Hash- und
Cleanupableitungen. Ein fehlender Intent ergibt nur bei konstruktiv sicher nie
aktivierter Ressource `zero/match`, sonst `zero/unproven`; ein Intent mit nicht
belegbarem Sendestatus ergibt `unknown/unproven`, exakt ein gültiger Sende-Ack
`one/match` und mindestens zwei bestätigte Sende-Acks `multiple/mismatch`.
Eine fehlende Session-ID beweist keine geschlossene Session, sobald
`Target.attachToTarget` möglicherweise oder bestätigt gesendet wurde. Nur
sicher nie gesendetes Attach erlaubt `targetSessionClosed: confirmed` und
Detach `zero/match`; ohne bindbare Session bleiben Sessionabschluss und Detach
`unproven`, ein korrelierter exakter Detach-Erfolg bestätigt den Abschluss.
Connection-Close ohne korrelierten Detach-Erfolg bestätigt ihn niemals.
Dieselbe epistemische Trennung gilt symmetrisch für `Network.enable`,
`Network.disable` und `networkDomainClosed`: Sicher nie gesendetes
Enable bestätigt den Domainabschluss mit Disable `zero/match`; möglicherweise
oder bestätigt gesendetes Enable bleibt ohne korrelierten exakten
Disable-Erfolg unbewiesen. Eine gebundene Session wird bei sicher nie
gesendetem Enable dennoch nach der bestehenden Detachmatrix behandelt.

Über die unveränderte öffentliche Foundation-API bleiben
`candidateObserverGate: PASS` und PASS-spezifische Findings konstruktiv
unerreichbar; öffentliche Foundationresultate können daher nur
`FAIL/observer-invalid` oder `UNPROVEN/inconclusive` enthalten. Die
vollständigen privaten Gate-/Findingableitungen dürfen im späteren
Implementierungsslice ausschließlich über die beschlossene temporäre Kopie der
exakten Produktionsquellbytes geprüft werden: Ein exakt einmal passender
lexikalischer Anker darf ausschließlich testlokale Exports ergänzen; nur diese
Kopie wird
seriell importiert, im `finally` entfernt und ihre Entfernung bestätigt. Kopie
und Resultate bleiben `NOT_EVIDENCE`, während die öffentliche Original-API die
Unerreichbarkeit black-box belegen muss. Netzwerkfreiheit gilt für
Foundationmodul, neue fokussierte Tests, Effects und jeden
Diagnoselauf dieses Slices. Die unveränderte Repository-Regressionsprüfung
darf ausschließlich ihre zwei bestehenden kurzlebigen Loopback-Fixtures
`tests/localSyncGatewayHttpServer.test.js` und
`tests/n8nCloudIngressProbe.test.js` ausführen; daraus folgt keine Erlaubnis
für neue, externe oder diagnostische Netzwerkaktivität.

ADR 0034 implementierte oder autorisierte weder Foundation, Tests, Adapter
noch Runtimevorgang. ADR 0035 ist am `2026-09-05` angenommen, ersetzt ADR 0034
formal und keinen weiteren ADR. ADR 0034 bleibt mit bytegleichem Hauptteil ab
`## Kontext` als historische Entscheidungsebene erhalten. Alle nicht
ausdrücklich korrigierten ADR-0034-, ADR-0033- und ADR-0032-Regeln gelten fort.
ADR 0035 implementiert oder autorisiert weder Foundation noch Tests, Adapter
oder Runtimevorgang. `schemaVersion: 1`, öffentliche Factory,
ein öffentlicher Export, sieben Intentarten, sechs Protocol Commands, 59
Replayvergleiche, 17 Integritychecks, zehn Stages, zehn Capzustände und 20
Cleanupchecks bleiben unverändert. Ebenso unverändert bleiben das
ADR-0029-`overallGate: FAIL`, `causeStatus: CAUSE_NOT_PROVEN` und die
konstruktive Unerreichbarkeit von Candidate-`PASS` über die öffentliche API.

Der danach getrennt autorisierte netzwerkfreie Implementierungsslice ist
abgeschlossen. `scripts/browser/browserSyncTransportRuntimeDiagnosticObserver.js`
enthält die importinaktive Effects-as-Data-Foundation mit genau einem
öffentlichen Export; die getrennte Suite
`tests/browserSyncTransportRuntimeDiagnosticObserver.test.js` besteht mit
422/422 Tests. Die unveränderten Bestandsprüfungen bestehen mit 423/423,
466/466 und 735/735 Tests; die vollständige serielle Suite mit 2177/2177, also
exakt `1755 + 422`, jeweils ohne Fehlschlag, Cancellation, Skip oder Todo. Der
Produktions-Build transformiert weiterhin exakt 46 Module und
`bundle:n8n:check` bleibt driftfrei. Die gebundenen Artefakt-, Manifest-,
Evidence- und Evaluationstring-Hashes sind unverändert. Foundationmodul und
fokussierte Tests erzeugten weder Browser-, CDP-, Gateway-, Vite-, Netzwerk-
noch Diagnoseruntimeaktivität; nur die vollständige Bestandssuite verwendete
ihre zwei unveränderten Loopback-Fixtures. Drei unabhängige read-only
Daybreak-xhigh-Reviews meldeten keinen belegten Befund. ADR 0036 wurde als
ausschließlich dokumentarische `BrowserSyncTransport Runtime Diagnostic
Adapter Boundary` vorgeschlagen, ist seit 2026-09-12 durch Jan ausdrücklich
angenommen und ergänzt ADR 0035, ohne einen ADR zu
ersetzen. Korrigiert sind: Dequeue liefert ohne Clockread, der nachgelagerte
Foundation-Clockintent liest einmal denselben Wert für Foundation und Ledger;
Setup/Cleanup nutzen `>=`, Capture nur `cap-fired`; bestätigte Verletzung hat
vor Evidenzdemotion und unabhängig von `zero|unknown|multiple|one` Stimuli
`FAIL/observer-invalid`-Präzedenz; nur Operand 53 projiziert den rohen
Vier-Codeunit-Portstring in sechs Codeunits einschließlich U+0022.
Die K2-Korrektur ist konstruktiv ausgearbeitet und im begrenzten R1–R4-Dokumentationsscope geprüft: Das disjunkte Profil
`derivation-conformance` exportiert neben der Factory nur Gate, Finding und
Finalizer und sperrt seinen öffentlichen Factorypfad synchron vor dem realen
Capabilityselector. `virtual-runtime-conformance` exportiert nur denselben
produktiven Owner, die vollständig definierte Producer-Eventgrenze und einen
einmaligen virtuellen Capabilityinstaller. Dessen exaktes Profil umfasst
Entropie, Clock, Runtime, Scheduler, Pipe, Launcher und Ressourcen; mutable
Bytes werden defensiv kopiert, Handles bleiben opaque und Raw-Fixtureevents
erreichen Foundationwerte nur über produktiven Parser, Ownerguard und FIFO.
Beide Namespaces besitzen exakt vier Namen, stammen aus bytegeprüften
Produktionsbytes außerhalb des Repositorys und bleiben
`adapterEvidenceEligible:false`; ein Selector-Poisonmutant muss jeden
Realfallback vor I/O töten. Die bestehende ADR-0035-Foundationtestkopie bleibt
unverändert.

`browser.engineBuild`, globale Portfreiheit, effektive Profil-/Netzzustände
und unabhängige Adapterattestierung bleiben ohne authentische Quelle
`UNPROVEN`. ADR 0036 implementiert oder autorisiert weder Adapter, Tests,
Launcher, Recordwriter, Diagnoselauf noch Persistenz.

Die angenommene Node-Core-Grenze kann Prozessnachfahren nicht über einen
Windows-Job-Owner binden und Profil-/Fragmentpfade nicht handle-relativ
löschen. Nach möglichem Spawn oder Create bleiben die betroffenen
Cleanupchecks `UNPROVEN`; Root-Childexit und Pfad-Vorcheck sind kein positiver
Cleanupbeweis. Ein sichtbarer Lauf bleibt geschlossen.

Im damaligen Vorschlagsstand war ADR 0036 wegen K4 nicht annahmereif: Einzelne Cancelpayloads
und spätere Projektionen tragen keine O0-Phasenbindung; daraus folgt weder
Injektivität noch Nicht-Injektivität der vollständigen öffentlichen Historie.
Der beschlossene bounded syntaktische Tracker kann unter seinem
Spiegelungsverbot keinen authentischen Pre-Cleanup-Marker für alle Pfade
auswählen, und ein Promisezaun kommt für Old-Cap sowie portlosen Pre-Cleanup zu
spät. Als minimale eindeutige Phasenbindung unter den bestehenden
Architekturgrenzen gewählt ist `D_K4`, genau eine synchrone argumentlose und
einmalige Foundationnotification `effectPort.observationClosed()` unmittelbar
nach `O0` und vor jedem Cleanup. Sie ist kein achter Intent und trägt weder
Purpose noch Closegrund. Diese Änderung der Sollgrenze ist durch ADR 0037
angenommen und im getrennten Foundation-Slice samt Fallmatrix, Deadline-
Proxytrap-Nachweis und Mutanten implementiert; die Suite besteht mit 595/595
Tests. Der unabhängige Implementierungsreview ist mit gebundenem PASS
abgeschlossen; Jan hat die geprüften Bytes unverändert committet. Ohne ein später
adapterseitig authentisch gebundenes `A_obs` gibt es weiterhin keinen Record.
Der R1–R4-Dokumentreview zu ADR 0036 und der unabhängige dokumentarische Review
zu ADR 0037 sind abgeschlossen; sie prüfen nicht die neuen Implementierungsbytes.

ADR 0035 adressiert ausschließlich den Testbarkeitswiderspruch des
internen Pending-Joins und drei Ableitungsregressionen. Die spätere
Testkopie-v2 darf die unveränderten Produktionsbytes nur in eine eindeutig
benannte `.mjs`-Datei eines aufgelösten Betriebssystem-Temporärverzeichnisses
außerhalb des Repositorys kopieren und dort über genau eine lexikalisch
eindeutige Exportdeklaration zusätzlich exakt diese vier bereits produktiv
verwendeten privaten Bindings öffnen:

- `deriveCandidateObserverGate` mit Arity 1, rein;
- `deriveCandidateFinding` mit Arity 1, rein;
- `createBrowserSyncTransportRuntimeDiagnosticRunMachine` mit Arity 1,
  zustandsbehaftet und tatsächlich vom öffentlichen Factorypfad verwendet;
- `requestBrowserSyncTransportRuntimeDiagnosticExchange` mit Arity 2,
  zustandsbehaftet und einzige produktive Exchange-Request-Grenze aller sieben
  Intentarten.

Der Konstruktor gibt in der Testkopie denselben produktiven Machine-State als
testkopielokal erreichbaren Handle zurück; die Exchange-Grenze wird mit genau
diesem Handle und dessen aktiver Lease adressiert. So bleiben Lease,
`nextIntentId`, Ledgerdeltas, kontrollierte Effekte und Owner-Settlement ohne
fünften Inspector-, Debug- oder Produktionsseam prüfbar. Die unveränderte
Konformitätskopie und gesonderte mutationswirksame Mutantenkopien sind
disjunkte Kopietypen. Nur Mutantenkopien dürfen die ausdrücklich
allowlisteten Join-Abweichungen tragen; keine Kopie darf als Evidenz dienen.
Alle Importe erfolgen seriell über eine File-URL; jede Kopie wird im `finally`
entfernt und ihre vollständige Entfernung bestätigt.

Die spätere Join-Matrix treibt dieselbe produktive Run-Machine über normale
Effects-as-Data-Übergänge getrennt nach `prestart`, `observation` und
`cleanup` bis zu genau einer `observable-pending` Lease. Ein zweiter Aufruf der
echten Exchange-Grenze muss vor Intentkonstruktion, ID-Erhöhung, Count- oder
Ledgermutation, Cap-, Snapshot- oder Cleanupmutation und vor Capability- oder
Portaufruf stoppen. Gegen den unmittelbar vorherigen Baselinesnapshot müssen
Intentanzahl, nächste Intent-ID, Portaufrufe, Sendcount und
Capabilityaufrufe jeweils Delta null besitzen; genau ein Exchange bleibt
pending. Ausschließlich `pendingInternalExchangeViolation` wird mit der
jeweiligen Phase gesetzt.

Der finite Settlementteil ist exakt das 18-Fälle-Produkt aus drei Phasen,
`fulfillment|rejection` und den Zeitlagen `pre-invocation`,
`synchronous-post-invocation` sowie `observable-pending`. Im ersten Fall gibt
die Capability ein bereits gesetteltes Promise zurück, im zweiten wird das bei
Rückgabe noch pending Promise unmittelbar danach gesettelt, und im dritten
erst nach dem zweiten Boundaryaufruf. In allen drei Fällen erfolgt dieser
zweite Aufruf synchron im selben Turn vor jedem kontrollierten Handlerzutritt
und ohne Microtask-Checkpoint; bis zum Handler bleibt die Lease
`observable-pending`.

Fulfillment und Rejection werden in allen 18 Fällen ohne Lesen von Payload
oder Grund geprüft. Danach sind Lease
und Port geschlossen, `activeExchange` ist `null`,
`furtherExchangeCount: zero`, und lebende Caps werden `terminal-unknown`.
Prestart endet statisch ohne
`O0` oder Cleanup-Ledger; Observation setzt sticky `V`, friert `O0` und erlaubt
nur portlosen Cleanup; Cleanup bewahrt `O0`, setzt `cleanupViolation` und
endet mit `cleanup-terminal-failure`. Späte oder doppelte Handler bleiben
token- und zustandsgegatete `undefined`-No-ops.

Forever-pending ist von den 18 settelnden Fällen getrennt und wird nicht als
empirisch beobachtete Unendlichkeit behauptet.
Die dynamische Probe bestätigt nach sofortiger Prüfung und exakt drei
testlokalen Microtask-Checkpoints unveränderte Deltas, genau einen pending
Exchange, null Run-Settlements sowie weder künstliches `O0`, vorzeitigen
Cleanup, Terminalmaterialisierung noch weitere Capability oder Intent-ID.
Eine zusätzliche Probe wartet den Owner-Run bewusst nicht ab. Erst zusammen
mit der vollständigen privaten Transitionstabelle, nach der aus
`observable-pending` ohne kontrollierten Fulfillment- oder Rejectionhandler
kein Fortschritts-, Snapshot-, Cleanup-, Terminalisierungs- oder Resolvepfad
existiert, bildet dies den Nachweis. Timer, Timeout, `Promise.race`, Retry,
Polling, zweiter Port und konkurrierender Resolver bleiben ausgeschlossen.

Die mutationswirksame Matrix muss mindestens einen umgangenen oder verspäteten
Join-Guard, zweite Intent-/ID-/Count-/Ledger-/Port-/Capabilitywirkungen,
Freigabe zu `idle`, künstliches Owner-Settlement, vorzeitiges `O0` oder
Cleanup, verlorene Phasenklassifikation und Mutation des eingefrorenen `O0`
im Cleanupfall töten. Die drei zusätzlichen öffentlichen Black-box-
Regressionen binden ferner einen fortlaufenden
`lastValidBrowserNetworkTimestamp` einschließlich `10 -> 12 -> 11`, die
sticky mehrdeutige Attribution einer Endpoint-Response mit unbekannter
Request-ID und die Antwortdublette von `Target.getTargets`. Eine Dublette ist
nie ein zweiter Intent oder Send-Ack; ein exakt einmal bestätigter Send bleibt
`one/match`. Diese Anforderungen sind nun implementiert und fokussiert geprüft.

Die implementierte einzige API ist
`createBrowserSyncTransportRuntimeDiagnosticObserver({ effectPort,
runBinding })`: Factory-Arity `1`, exakt die beiden Optionskeys, Port exakt
`{ exchange, observationClosed }` in dieser Reihenfolge, keine Realdefaults und
kein Factoryeffekt. Beide Portfelder sind erforderlich und werden je genau
einmal descriptorbasiert als Own Data erfasst. Für `observationClosed` wird
genau einmal der eigene nicht-enumerable Data-Descriptor `length: 0` geprüft;
weitere Callable-Klassifikationen oder spätere Lengthprüfungen erfolgen nicht.
Die erfolgreiche Factory liefert eine frische gewöhnliche tief eingefrorene
`{ run }`-API.
`run.length === 0` verwendet privat `runState = unused|active|terminal` und
`activeRunToken = 1|null`. Der erste Aufruf wird synchron vor seiner
Arityprüfung alleiniger Owner; bei gültiger Arity transferiert er nicht
reentrant beobachtbar `capturedExchange -> activeExchange` und
`capturedObservationClosed -> activeObservationClosed` und löscht beide alten
Slots. Falsche Erst-Arity und ein terminaler Prestartpfad verwerfen beide
Rollen ohne Notification. Zweit-, Parallel-
und reentrante Nicht-Owner erhalten eigene statisch erfüllte Fehler-Promises,
ohne Slots, Ownerzustand, Zähler, Effekte oder Cleanup zu berühren.

Das Verbot erhaltener Eingabereferenzen betrifft dauerhafte Datenhaltung und
alle Outputgraphen. Genau zwei callerlieferte Capabilityrollen sind jeweils
zeitlich disjunkt in ihrem Capture- und danach ihrem aktiven Owner-Slot
zulässig; identische Funktionsidentitäten für beide Rollen sind erlaubt.
Der Portcontainer wird nach der einmaligen Own-Data-Erfassung verworfen.
Exchangeaufrufe verwenden nur die erfasste Apply-Intrinsic, `undefined` und
ein frisches geschlossenes Frozen Intent. Die Capabilities werden nie
ausgegeben, serialisiert, eingefroren, persistiert, verglichen oder als
Provenienz verwendet. Der Owner löscht `activeExchange` nach dem letzten
benötigten Exchange und vor Promise-Erfüllung; der Exchange-Portschluss
verwirft eine noch für `O0` benötigte Notification nicht. Ein ewig pending
Exchange darf den Lauf pending halten.

Unmittelbar nach dem erfolgreichen Freeze und Binden von `O0` konsumiert der
einzige zentrale Callsite in `freezeObservationSnapshot` die Notification:
aktiven Slot löschen, `armed -> invoking`, synchron per erfasster Apply-
Intrinsic mit `undefined` als Receiver und null Argumenten aufrufen,
anschließend `consumed`. Erst danach folgen Cleanup-Phase, Old-Cap-Scan und
Cleanup-Ledger. Vorstartiges Verwerfen lautet `armed -> discarded`.
Ausschließlich der Rückgabewert `undefined` ist gültig; jeder andere Wert,
Throw oder interner Exchange-Reentranzversuch latcht einen statisch redigierten
sticky Cleanupverstoß, ohne `O0` zu ändern. Der Reentranzguard liegt nach
Arity-/Identitätsprüfung und vor Profilreflection, Join, IDs, Zählern, Ledger
und Effekten. Rückgabewerte werden weder reflektiert noch assimiliert oder
awaited; Fehlergründe werden nicht gebunden. Der lokale Callback- und
Rückgabewertbezug endet unmittelbar mit diesem synchronen Callsite.

Vier transiente Referenzrollen sind geschlossen: aktueller
Exchange-Promise-Kandidat; aktueller Fulfillmentgraph jeder Ack-Art;
unreflektierter Dequeuegraph während seines Clock-Samples; und synchron
benötigte allowlistete Nachfahr-, Descriptor- und Prototypreferenzen. Nur beim
Clock-Sample ist die festgelegte Überlappung erlaubt. Nullstellige
Rejectionhandler lesen weder Parameter, `arguments` noch Grund; der erzeugte
Folgepromise wird nie gespeichert. Factoryoptions, `runBinding`, Portcontainer
und alle übrigen Inputgraphen werden nach dem Kopieren begrenzter primitiver
Blätter verworfen. Keine callerlieferte Referenz erreicht `FoundationResult`,
`FoundationProjection`, Pre-Cleanup-Snapshot oder Cleanup-Ledger.

Der einzige Effects-Port verarbeitet exakt sieben Intentarten:
`capability-probe`, `controller-clock-sample`, `cap-arm`, `cap-cancel`,
`protocol-command-send`, `observation-dequeue`, `cleanup-step`. Jedes Intent
ist `{ intentId, kind, payload }`, frisch, gewöhnlich, geschlossen, tief
eingefroren, ab ID `1` lückenlos und nicht persistent. Für jeden Kandidaten
gilt ausschließlich das Beobachtungsprofil
`currently-observable-local-native-promise-profile`: exact-once OwnKeys-,
Prototyp-, Constructor-, Species- und Then-Descriptorprüfung unmittelbar vor
genau einer Anwendung der erfassten nativen `then`-Intrinsic. Das behauptet
weder Same-Realm- oder Erzeugungsrealmherkunft noch Constructor-, Subclass-,
Native- oder Proxyfreiheit. Beide kontrollierten Handler geben nur primitives
`undefined` zurück; der nullstellige Rejectionhandler liest weder Parameter,
`arguments` noch Grund. Statische Redaction gilt nur für
Foundation-kontrollierte Resultate und Handler. Ein schon oder später
zurückgewiesener Kandidat, dessen Profil vor Handlerinstallation scheitert,
kann getrennt einen hostabhängigen `unhandledrejection`-/
`unhandledRejection`-Kanal mit ursprünglichem Grund auslösen; Eintritt,
Zeitpunkt, Häufigkeit, Inhalt, Prozessfortsetzung und Unterdrückbarkeit werden
nicht zugesichert.

Die private Exchange-Lease lautet exakt `idle | observable-pending |
settlement-unobservable | closed`; nur `idle` erlaubt einen Portaufruf.
Erst der Eintritt in einen kontrollierten Fulfillment- oder Rejectionhandler ist
`observed-settlement` und gibt sie vor der intent- und zustandsspezifischen
Transition zu `idle` frei. Synchroner `exchange`-Throw, malformed
Promise-Kandidat, Promiseprofil-Reflectionthrow oder native-Then-Throw vor
Handlerzutritt ist `settlement-unobservable` und setzt mit höchster Präzedenz
exakt `lease: closed`, `portState: closed`, `activeCapability: null`,
`affectedCapState: terminal-unknown` und `furtherExchangeCount: zero`.
`activeExchange` wird dabei gelöscht; Cancel, Retry und jeder Folge-Exchange
sind verboten. Pre-start endet portlos statisch, während Observation entstehen
sticky `V`, `O0` und portloser Cleanup, und nach `O0` bleibt der Snapshot bei
`cleanupViolation` und gegebenenfalls `cleanup-terminal-failure` unverändert.
Ein malformed Fulfillment nach kontrolliert beobachtetem Settlement bleibt
davon getrennt. Ein gültiges dauerhaft pending Promise hält
den gesamten Run pending. Fordert die interne Maschine dennoch einen zweiten
Exchange an, wird er vor Intent, ID, Zähler und Portaufruf unterdrückt; allein
das ursprüngliche Promise bleibt. Bei dessen Settlement entsteht ohne
nutzbares `idle`-Fenster je nach Bereich ein statischer Pre-start-Fehler,
sticky `V` mit lokalem Cleanup oder nach dem Snapshot nur
`cleanupViolation`; Fulfillmentgraph und ein etwa gehaltener Dequeuegraph
werden ungelesen verworfen. Bleibt das Original pending, bleibt auch der Run
pending.

Alle erreichbaren kontrollierten Rejection-Tupel sind ausschließlich
`observed-settlement` und geschlossen. Probe und Setup-Origin-Clock enden
pre-start statisch; ein nach beobachteter Rejection
oder malformed Ack bei wieder `idle` unklarer Setup-Arm erhält genau einen
Best-effort-Cancel, während ein unobservables Arm-Settlement das vollständige
Closed-Tupel setzt und ohne Cancel oder Exchange endet. Während Observation setzen Setup-Send,
Setup-/Capture-Dequeue-Clock, Setup-/Capture-Dequeue und Capture-Arm zuerst
ihren spezifischen `V`-Zustand und quieszenzieren einen bekannten Cap danach
genau einmal vor `O0`; exakter, beobachtet fehlerhafter, unobservabler und
pending Cancel besitzen je einen eindeutigen Ausgang. Eine Rejection des
bereits laufenden Cancels erzeugt keinen zweiten Cancel. Beobachtete Cleanup-
Rejections ändern nur Ledger und bei offenem Port sichere Folgeschritte; ein
unobservables Settlement finalisiert portlos. Alle anderen kontrolliert
beobachteten Rejection-Tupel sind
intern unmöglich und allein dem allgemeinen Catch-all vorbehalten. Ein bereits
am Capture-Arm unobservables Settlement ist davon getrennt: Das vollständige
Closed-Tupel, `closeClass: V` und Evaluate `zero` werden gesetzt; ohne Cancel
oder weiteren Portaufruf folgen unmittelbar `O0` und lokaler portloser Cleanup.

`runBinding` besitzt exakt neun Keys und kopiert ausschließlich statische
primitive Blätter. `replayOperands` enthält exakt die 59 kanonischen
`{ fieldId, observationState, replayValue }`-Einträge; historische Werte,
Vergleichsbasis und Ergebnisse bleiben privat. Caller dürfen insbesondere
keine Gates, Findings, Causes, Counts, Statuswerte, Hashgleichheit,
Provenienzboolesche Werte, Runtimeautorisierung, IDs oder Evaluationbytes
liefern. Alle Grenzen, historischen Werte und Cross-Field-Invarianten stehen
vollständig in ADR 0033 und im Living Contract.

`attemptStarted` gilt erst nach positivem Capabilityprofil, gültigem
`m_setup`, sicherer Setupdeadline, bestätigtem Setupcap und eingefrorener Stage
1. Alle geschlossenen Inputknoten werden exact-once descriptorbasiert geprüft;
offene CDP-Hüllen nur über allowlistete Descriptoren. Fehler vorher erzeugen
keine Projection, keinen Snapshot und kein Cleanup. Nach `attemptStarted` und
vor `O0` sind bestätigte Verstöße sticky `V`; nach `O0` bleibt der Snapshot
unverändert und nur der Cleanup-Ledger darf sich ändern. Für Setup und Cleanup entscheidet
`m_answer >= deadline` einschließlich Gleichheit vor jeder
Envelope-Reflection allein aus Capzustand und Rohzeit; der Wert bleibt am Cap
vollständig ungelesen. Capture wird nur durch sein korreliertes Ereignis und
nicht durch `S && N` geschlossen. Das erste irreversible
Capture-Connection-Close ergibt `U/capture-terminal-unproven`,
`captureWindowState: truncated` und `observationCloseReason:
capture-terminal-unproven`; Connection-Close und Capturecap konkurrieren nur
in Dequeue-Reihenfolge. Ein aktiver Capturecap wird auf diesem Pfad vor dem
Snapshot genau einmal storniert: exakter Ack bewahrt `U`; beobachtete Rejection
oder malformed Ack promoviert vor dem Snapshot zu `V`. Unobservables Settlement
promoviert ebenfalls zu `V`, setzt aber das vollständige Closed-Tupel und lässt
nach `O0` nur portlosen Cleanup ohne zweiten Cancel oder Exchange zu. Ein
gültiges pending Cancel hält den Run ohne Snapshot pending.

Nur der exakte Evaluate-Ack `sent-and-capture-cap-started` bestätigt atomar
Send und Captureaktivierung. Eine durch den kontrollierten Handler beobachtete
Rejection des genau einmal an den Port übergebenen Evaluate-Exchange-Promises
ist `observed-settlement` und setzt zwingend `lease: idle`,
`closeClass: V` und `cap: activation-unknown`; sie beweist weder Send
noch Nichtsenden, Capaktivierung, Evaluation, Factory-, Transport- oder einen
späteren Stimulus. Die Projektion lautet dann exakt
`controllerEvaluateIntentCount: one`,
`Runtime.evaluate.observedCountClass: unknown`,
`Runtime.evaluate.result: unproven`, `mainWorldEvaluationCount: unknown`,
`transportFactoryCallCount: unknown`, `factoryCallCount: unknown`,
`transportCallCount: unknown`, `evaluateReplyCountClass: unknown`,
`productEvidenceComplete: false`, `captureWindowState: truncated` und
`publicSettlement: null`. Danach ist ausschließlich genau ein Cancel der
gebundenen Capture-Arm-Intent-ID zulässig: exakter Ack ergibt `cancelled` bei
fortgeltendem `V`; beobachtete Rejection oder malformed Ack ergeben
`terminal-unknown` und initiales `cleanupViolation`; unobservables Settlement
setzt das vollständige Closed-Tupel und erlaubt nur lokalen portlosen Cleanup
ohne zweiten Cancel oder sonstigen Exchange;
ein gültiges pending Cancel hält den Run pending. Es gibt weder zweiten
Evaluate-Send noch Capture-Dequeue. Jeder kontrollierte Rejectionhandler
dispatcht nach Freigabe der Lease zuerst über das intern gebundene Tupel
`{ phase, intentKind, intentId, capKind, capState }`, dann folgt erforderliche
Capquieszenz und erst danach Snapshot oder Cleanup. Der allgemeine Catch-all
ist allein für ein unmögliches internes Tupel zulässig.

Evaluate-Intent, bestätigter Send, Evaluate-Reply, Main-World-Auswertung,
Factoryaufruf, Transportaufruf und Networkrequest sind getrennte Achsen;
Intent ist kein Sendbeweis, POST kein Transportaufrufbeweis und Reply kein
Sendwiederholungsbeweis. Controllerabgeleitete `factoryCallCount` und
`transportCallCount` besitzen `zero | one | unknown`; `zero` ist nur auf
konstruktiv geschlossenem Pfad zulässig, `unknown` niemals callerlieferbar.
Ein unterdrückter zweiter Exchange erzeugt keinen Intent, keine ID und keinen
Count; ein dabei ungelesen verworfener Ack bleibt `unknown`, nie `multiple`.

Die Capzustände lauten exakt `absent | arm-pending | armed |
pending-activation | active | activation-unknown | cancel-pending | cancelled
| fired | terminal-unknown`. Arm, Aktivierung, verarbeiteter Cap, falsche,
vorzeitige, späte und doppelte Cap-ID sowie alle vier Cancelausgänge sind
total; pro Arm gibt es höchstens einen Cancel, keinen Retry und keinen zweiten
Cancel. Setup-/Capture-Quieszenz vor beziehungsweise nach Snapshot bleibt
pfadspezifisch und wird nicht vereinheitlicht.

Der frische referenzfreie Pre-Cleanup-Snapshot `O0` friert `U`, `V`, `C`,
`closeClass`, Stages 1 bis 8, Replay, Settlement, Requestbudget, Counts und
Observationwerte unwiderruflich ein. Vor `O0` wird ein bestätigter Clockverstoß
`V`; danach wirken Clock-, Routing-, Reflection-, Dequeue- und Cleanupausgänge
ausschließlich über Cleanup-Ledger, Checkzustände und Candidateableitung,
niemals rückwirkend über `V`. `cleanupViolation` und
`cleanup-terminal-failure` entstehen nur auf den dafür festgelegten Pfaden.
Cleanup trennt
privat `await-cleanup-protocol-responses(openCommandIds)` und
`await-cleanup-fact(checkId)`; unlesbares Routing oder Identifier erhalten
keine zufällige Checkzuordnung. `Network.disable` und
`Target.detachFromTarget`, erstes und doppeltes Connection-Close, beliebige
korrelierte Antwortreihenfolge und zwölf externe Schritte sind total; für
deren Rohfakten gilt `false -> failed`, `true -> unproven`. Die unveränderten
20 Cleanup-IDs werden mit `confirmed | failed | unproven` projiziert, nie mit
`pending`. Nach terminalen Checks 1 bis 19 wird der Cleanupcap genau einmal
storniert; nur exakter Ack erlaubt
`controller-clock-sample(cleanup-completion-after-cap-cancel)`. Ein
unobservables Cancel-Settlement erlaubt weder diesen Sample noch einen weiteren
Exchange. Für jeden nicht vollständig gültigen Completion-Sample gelten
zwingend `relativeMilliseconds: null` und `timingState: unavailable`; kein
vorheriger oder provisorischer Timingwert wird erhalten, gerundet, projiziert,
gehasht oder serialisiert, und eine gültige `receiptOrder` ist niemals gültiges
Timing. Daraus folgen Check 20, Stage 10, Timing und Receipt Order sowie exakt
`all-steps-terminal`, `cleanup-cap` oder `cleanup-terminal-failure`.
`cleanup.result` folgt der `FAIL`- vor `UNPROVEN`- vor `PASS`-Präzedenz, und
`cleanupFinalized` entsteht erst nach terminaler Ableitung.

`run()` erfüllt ausschließlich mit einem frischen tief eingefrorenen
Sieben-Felder-Result mit `[[Prototype]] === null` und ohne Own-`then`. Sein
Erfolg trägt `evidenceStatus: NOT_EVIDENCE`,
`runtimeAuthorized: false` und `persistenceAuthorized: false`. Die
17-Felder-`FoundationProjection` besitzt nur `candidateObserverGate` und
`candidateFinding`, aber kein `recordType`, echtes `observerGate` oder
`finding`; sie darf nicht persistiert oder als Evidenz verwendet werden.
`foundationSha256` bleibt `null`. Der exakt dokumentierte private einzeilige
Evaluationstring besitzt 4259 UTF-8-Bytes und SHA-256
`a623ffafee8dfcbc1d2ddc374cc35f0dbf800defd97619a3b58337d972090f7b`;
seine Actual-Send-Bindung sowie Commit-, Parser-, Pipe-, Timer-, Queue-,
Ressourcen- und Adapterprovenienz bleiben `unproven`.

Die Grenzen bleiben exakt 59 Replayvergleiche, 20 Cleanup-IDs und der private
ASCII-Evaluationstring mit 4.259 Bytes und unverändertem SHA-256. Die reine
Foundation kann kein echtes `observerGate: PASS` belegen; selbst ein
hypothetisches Kandidaten-PASS bleibt `NOT_EVIDENCE` mit
`runtimeAuthorized: false`, `persistenceAuthorized: false`, unverändertem
ADR-0029-`overallGate: FAIL` und `causeStatus: CAUSE_NOT_PROVEN`. Die getrennte
netzwerkfreie Effects-as-Data-Foundation einschließlich ADR 0037 ist
implementiert und mit 595/595 fokussierten Tests geprüft. ADR 0036 ist als dokumentarische Adaptergrenze
am 2026-09-12 ausdrücklich durch Jan angenommen. Die K2-Korrektur ist konstruktiv ausgearbeitet und im begrenzten
R1–R4-Dokumentationsscope geprüft. Die synchrone
`D_K4`-Foundationnotification nach `O0` ist durch ADR 0037 angenommen und
netzwerkfrei implementiert, unabhängig mit gebundenem PASS geprüft und durch
Jan unverändert committet. Der Foundationabgleich ist dokumentiert und sein
unabhängiger Dokumentreview mit gebundenem PASS abgeschlossen. Der damalige fachliche
Folgeschritt war ein eigener netzwerkfreier Adapterimplementierungs- und
Testslice nur auf gesonderten Auftrag. Adapterimplementierung, Adaptertests
und Diagnoseruntimevorgang bleiben in diesem Auftrag geschlossen.

ADR 0027 ersetzt ADR 0026 formal und übernimmt dessen Browser-SyncTransport-
Vertrag mit zwei präzisierten Nachweisgrenzen. Der erste Implementierungsversuch
wurde vor jeder Dateiänderung hart gestoppt; Working Tree, Index sowie die
beiden geplanten Zielpfade blieben unverändert, und weder Browser noch Netzwerk
oder Gateway wurden angesprochen. Ursache waren zwei unbeweisbare beziehungsweise
für gültige Version-1-Requests unerreichbare Nachweisanforderungen, keine
Produktlücke. Es entsteht weder eine neue API noch eine Dependency oder ein
zusätzlicher Seam. Die Implementierung bleibt bis zum Merge von ADR 0027
pausiert und ist danach der nächste getrennte Slice.

Der folgende Absatz hält den damaligen, inzwischen durch ADR 0027 ersetzten
Entscheidungsstand von ADR 0026 historisch unverändert fest:

ADR 0026 ergänzt ADR 0017, ADR 0020, ADR 0023 und ADR 0025, ersetzt keine
bestehende Entscheidung und legt ausschließlich den späteren lokalen
Browser-SyncTransport-Vertrag fest. Der Vertrag ist angenommen, aber noch
nicht implementiert. Es existieren weiterhin weder
`src/transports/browserSyncTransport.js` noch Browserrequest,
Browser-End-to-End-Fluss oder `src/main.js`-Komposition. Im damaligen
ADR-0026-Entscheidungsstand war der nächste Slice ausschließlich die isolierte
Implementierung dieses Moduls samt mutationswirksamer Unit-Suite; die
Browserkomposition sollte danach getrennt folgen. Im damaligen Abgleich ersetzt der
angenommene ADR 0035 ADR 0034 formal und übernimmt alle durch ihn nicht
korrigierten Regeln aus ADR 0034, ADR 0033 und ADR 0032. ADR 0034 bleibt mit
bytegleichem Hauptteil ab `## Kontext` historische Entscheidungsebene. Die
getrennte netzwerkfreie Effects-as-Data-Foundation einschließlich ADR 0037 ist
implementiert und mit 595/595 fokussierten Tests geprüft. ADR 0036 ist als
getrennter dokumentarischer Adapter-ADR am 2026-09-12 ausdrücklich durch Jan angenommen. Seine K2-Konstruktion ist
ausgearbeitet und im begrenzten R1–R4-Dokumentationsscope geprüft. Die für K4
notwendige synchrone Foundationnotification `effectPort.observationClosed()`
ist durch ADR 0037 angenommen und netzwerkfrei implementiert, unabhängig
geprüft und durch Jan unverändert committet. Der unabhängige Dokumentreview des
hier dokumentierten Foundationabgleichs ist mit gebundenem PASS abgeschlossen.
Ein eigener netzwerkfreier Adapterimplementierungs- und Testslice benötigt
weiterhin einen gesonderten Auftrag.
Adapterimplementierung, Adaptertests und sichtbarer Diagnoselauf bleiben
geschlossen.

ADR 0022 ergänzt nun die lokale, importseitig und standardmäßig
netzwerkinaktive n8n Cloud Ingress & Runtime Evidence Gate Foundation. Es wurde
kein Cloudrequest ausgeführt oder Tenant verändert; der tenantgebundene
Messstatus bleibt `UNPROVEN`. Der gepinnte öffentliche Stable-Stand
`n8n@2.35.4` am Commit
`d2ce3c084c228622c2ffe7c245d25870430e18a9` zeigt `gzip`-/`deflate`-
Dekomprimierung vor `req.rawBody` sowie den erfolgreichen Standard-Header-Auth-
Wert im Webhook-Runtime-Output. Diese beiden commitgebundenen Teilgates und das
aktuelle Aktivierungsgate sind `FAIL`; sie sind keine Tenantbehauptung.
`FAIL` und `UNPROVEN` halten die Aktivierung geschlossen.

Das Boundary-Artefakt bleibt ein korrektes, aber weiterhin nicht komponiertes
und nicht aktiviertes n8n-Derivat; das Evidence-Tool komponiert es ausdrücklich
nicht. ADR 0025 ist im lokalen Gateway-Prozess implementiert: Ein manuell
gestarteter lokaler Gateway kann ausschließlich den exakt leeren synthetischen
`syncTest` synchron an den lokalen SyncAgent übergeben und eine defensiv
projizierte normale Response mit HTTP `200` ausgeben. Der Browser-SyncTransport
ist gemäß ADR 0027 isoliert implementiert und netzwerkfrei geprüft, bleibt aber
vom `SyncService`, von `src/main.js` und von jedem Browser-End-to-End-Fluss
getrennt. OpenAI-, lokaler Modell- und n8n-Adapter sind weder autorisiert noch
implementiert; es entsteht kein externer oder privater Datenfluss.

Nicht Bestandteil des veröffentlichten `v0.2.0` waren:

- der LearningHub Local MVP aus `v0.2.1`;
- der LichtwaldLog Local MVP aus `v0.2.2`;
- Import oder Export von PromptVault-Daten;
- Synchronisierung, geräteübergreifende Speicherung oder automatische
  Cloud-Sicherung;
- Airtable-Integrationen;
- Webhooks oder die Anbindung des SyncAgent;
- echte LLM- oder Agentenlogik;
- Authentifizierung und Benutzerverwaltung;
- ein eigenes Backend;
- produktives Deployment;
- echte private oder gesundheitsbezogene Daten im Portfolio-Modus.

## Verbindliche Entwicklungsreihenfolge

Seit dem 26.10.2026 gilt die begrenzte Ausnahme aus
[ADR 0041, Abschnitt 8.2](docs/decisions/0041-isolated-local-same-origin-sync-test.md#82-angenommene-begrenzte-ausnahme)
ausschließlich für die isolierte, lokale und providerfreie
Same-Origin-Komposition des synthetischen `syncTest` unter Windows und ihre gesondert
erlaubte Prüfung. Nur für diesen Umfang ersetzt der engere Betriebs- und
Abnahmevertrag die dort genannten alten Diagnosevoraussetzungen. Die
Diagnose selbst bleibt offen. Umsetzung und jede Prüfebene benötigen einen
eigenen Auftrag. Private Fachmodule, Anwendungskomposition und produktive
Nutzung sind von der Ausnahme ausgeschlossen.

Der netzwerkfreie Adapter wurde mit
[PR #70](https://github.com/Varudan/goldendawn-os/pull/70) übernommen.
Der offene Betriebsnachweis für den isolierten Produktpfad folgt
[ADR 0041 §§8–9](docs/decisions/0041-isolated-local-same-origin-sync-test.md#8-status-und-getrennte-freigabezeitpunkte).

Halte diese Reihenfolge der Hauptmeilensteine ein:

1. `v0.2.0`: lokales Command Center und PromptVault;
2. `v0.2.1`: LearningHub Local MVP;
3. `v0.2.2`: LichtwaldLog Local MVP;
4. `v0.3.0 – Local SyncAgent and Transport Foundation`;
5. `v0.4.0`: DataAgent und Airtable;
6. `v0.5.0`: TestAgent und Lerntests;
7. `v0.6.0`: Integration der zuvor eingeführten lokalen und externen Bausteine;
8. `v1.0.0`: abgesicherte, dokumentierte Portfolio-Version.

Die gesamte Reihe `v0.2.x` bleibt bewusst lokal. `v0.3.0` bereitet die
Kommunikation zunächst transportneutral und danach vollständig lokal vor;
optionale externe Provider folgen erst nach dem lokalen End-to-End-Pfad und
eigenen Entscheidungen. Zusätzliche Unterversionen dürfen zwischen den
Hauptmeilensteinen liegen, dürfen deren Reihenfolge und Architekturgrenzen aber
nicht verändern.

Die folgende Implementierungsreihenfolge bleibt verbindlich. Die
Adapterimplementierung ist abgeschlossen. Die Ausnahme aus ADR 0041
ändert nichts an den **Schritten 28–31**. Nach dem lokalen
End-to-End-`syncTest` sind die systemweiten Betriebsgrenzen umzusetzen und zu prüfen,
bevor über einen Provider entschieden wird. Die getrennten Adapter und
die weiteren Entscheidungen nach Schritt 31 bleiben erforderlich.

1. ADR 0023 entscheidet „lokaler SyncAgent, optionale Provider“;
2. ein vollständig lokaler, modellfreier und importinaktiver SyncAgent-Kern
   implementiert ausschließlich `syncTest`;
3. lokales SyncGateway und lokaler SyncAgent werden getrennt und kontrolliert
   komponiert;
4. ADR 0026 entscheidet den konkreten Browser-SyncTransport-Vertrag;
5. ADR 0027 korrigiert dessen unbeweisbare Realm-Provenienzanforderungen und
   trennt den privaten Request-Cap von der öffentlich erreichbaren Version-1-
   Körpergröße;
6. der gemäß ADR 0027 entschiedene Browser-SyncTransport wird isoliert mit der netzwerkfreien
   mutationswirksamen Unit-Suite `tests/browserSyncTransport.test.js`
   implementiert, weiterhin ohne `src/main.js`-Komposition; vor Merge wird Tor
   A anhand der tatsächlichen Implementierung erneut geprüft;
7. ADR 0028 ersetzt ADR 0027 formal, übernimmt dessen beide Korrekturen und
   entscheidet die private feste v1-Wire-Policy gegen die damals bestätigte
   Validator-Integritätslücke;
8. die feste v1-Wire-Policy ist transportlokal samt der vollständigen
   netzwerkfreien mutationswirksamen ADR-0028-Matrix implementiert, ohne
   Contract-, Bundle-, Manifest- oder Generatoränderung;
9. ADR 0029 entscheidet das geschlossene, an `T₀` und allowlistete
   Negativdeltas gebundene Local Browser Runtime Evidence Gate, ohne einen
   Runtimevorgang auszuführen oder zu autorisieren;
10. der einmalig autorisierte, reale und kontext-/versionsgebundene Chrome-
   Runtime-Nachweis wurde nach dem positiven Vektor stopregelkonform beendet:
   `normalSyntheticTransport` und Gesamtgate sind `FAIL`, PNA/LNA sowie alle
   nicht ausgeführten Negativkontrollen bleiben `UNPROVEN`;
11. ADR 0030 entscheidet die passive BrowserSyncTransport-Runtime-
    Diagnosegrenze; ADR 0031 ersetzt sie formal; ADR 0032 ersetzt ADR 0031,
    totalisiert Setup-, vollständige Capture-, Timing-, Hash-, Projection-,
    Replay-, Snapshot-/Ledger- und Cleanupgrenzen, ohne Foundation, Adapter oder
    Lauf zu implementieren oder zu autorisieren;
12. ADR 0033 ersetzt ADR 0032 formal, übernimmt dessen nicht ausdrücklich
    korrigierte Regeln und entscheidet API, Capabilityreferenz,
    Effects-Protokoll, Frühfehler, Projection und `NOT_EVIDENCE`; ADR 0032
    bleibt historische Entscheidungsebene;
13. ADR 0034 ersetzt ADR 0033 formal und übernimmt alle nicht ausdrücklich
    korrigierten Regeln aus ADR 0033 und ADR 0032; ADR 0033 bleibt mit
    bytegleichem Hauptteil ab `## Kontext` historische Entscheidungsebene;
14. ADR 0035 ersetzt ADR 0034 formal und dokumentiert als angenommener
    Korrekturslice ausschließlich die ausführbare Testkopie-v2 für den internen
    Pending-Join, die 18 finiten Phasen-/Outcome-/Zeitlagenfälle, das getrennte
    Forever-pending-Oracle sowie die drei Ableitungsregressionen, ohne
    Foundation oder Tests zu implementieren; ADR 0034 bleibt mit bytegleichem
    Hauptteil ab `## Kontext` historische Entscheidungsebene und alle nicht
    ausdrücklich korrigierten ADR-0034-, ADR-0033- und ADR-0032-Regeln gelten
    fort;
15. die reine effects-as-data-Diagnosefoundation ist in einem eigenen
    vollständig netzwerkfreien Implementierungsslice erstellt und mit 422/422
    fokussierten Tests geprüft;
16. ADR 0036 schlug Raw-Pipe-, Parser-, Queue-, Ressourcen-, Cap-/Timer-,
    Adapter-, Launcher-, Provenienz- und Hashbindung ausschließlich
    dokumentarisch vor und arbeitete K2 über zwei disjunkte Testkopieprofile
    konstruktiv aus; der begrenzte R1–R4-Dokumentreview ist abgeschlossen; Testnachweise bleiben offen;
    die K4-Foundationentscheidung ist durch ADR 0037 angenommen; die synchrone
    `effectPort.observationClosed()`-Notification unmittelbar nach `O0` ist
    inzwischen getrennt implementiert und mit 595/595 fokussierten Tests geprüft;
17. der unabhängige R1–R4-Dokumentreview ist abgeschlossen;
18. ADR 0037 entscheidet D_K4 als gezielte Ergänzung von ADR 0035; der
    unabhängige dokumentarische Review ist abgeschlossen und Jan hat ADR 0037
    am 2026-09-08 ausdrücklich angenommen;
19. der getrennte Foundationimplementierungs- und Testslice hat die angenommene
    Notification und ihre sieben Fallklassen umgesetzt; der gebundene
    Daybreak-xhigh-Implementierungsreview und Jans Featurecommit sind abgeschlossen;
20. der gesonderte ADR-0036-Abgleich gegen neue Load-/Hash-/Port-/Testverträge
    ist dokumentiert, sein unabhängiger Dokumentreview mit gebundenem PASS
    abgeschlossen und ADR 0036 anschließend am 2026-09-12 ausdrücklich durch
    Jan angenommen; danach sind Arraydescriptor-Korrekturreview und Jans
    unveränderter Korrekturcommit abgeschlossen und der aktuelle Load-/Hashabgleich
    dokumentiert. Vor dem neu gebundenen, ausdrücklich beauftragten
    netzwerkfreien Adapterimplementierungs- und Testslice folgen separat
    unabhängiger Dokumentreview der acht neuen Rohbytefassungen und bei Erfolg
    Jans manueller Dokumentationscommit;
21. erst danach werden Zielbrowser, `T_replay`, Observer, höchstens ein
    Transportstimulus, Benutzerinteraktion und Cleanup separat autorisiert;
22. der einmalige sichtbare Diagnoselauf wird ausgeführt und getrennt
    dokumentiert;
23. nur bei ausreichendem Befund folgt ein neuer Produktentscheidungs-ADR;
24. Produktänderungen erfolgen ausschließlich in einem eigenen
    Implementierungsslice;
25. anschließend wird ein vollständig neuer ADR-0029-Runtime-Evidence-Lauf mit
    neuer Run-ID und vollständiger Gatematrix separat autorisiert;
26. die lokale Browserkomposition folgt nur nach dessen Gesamt-`PASS` als
    eigener Entscheidungs- und Implementierungsslice;
27. der Browser-End-to-End-`syncTest` folgt danach als weiterer getrennter
    Slice;
28. globale/systemweite Missbrauchs-, Parallelitäts-, Zeit- und
    Ressourcenbegrenzung für den lokalen Pfad wird ergänzt;
29. erst danach werden Provider gesondert entschieden;
30. OpenAI-, lokaler Modell- und n8n-Adapter folgen jeweils als getrennte
    Slices;
31. private Daten, weitere Aktionen, Tools und Nebenwirkungen folgen nur nach
    neuen Contract-, Identitäts-, Berechtigungs-, Replay-, Idempotenz- und
    Datenschutzentscheidungen.

**Historischer Zwischenstand vor PR #70.** Die Schritte 1 bis 9 sind mit ADR 0023, ADR 0024, der Implementierung von ADR
0025, der Annahme von ADR 0026, ihrer formalen Ersetzung durch ADR 0027, der
isolierten BrowserSyncTransport-Implementierung samt netzwerkfreier
mutationswirksamer Unit-Suite, der Annahme von ADR 0028 sowie der
transportlokalen Policyimplementierung und ihrer kausalen Testmatrix
und der Annahme von ADR 0029 abgeschlossen. Schritt 10 wurde einmalig
ausgeführt und mit Gesamt-`FAIL` stopregelkonform beendet; nur der positive
Vektor lief, die Negativvektoren blieben `UNPROVEN`. Schritt 12 ist mit der
Annahme von ADR 0033 abgeschlossen; ADR 0033 ersetzt ADR 0032 formal, ADR 0032
bleibt historische Entscheidungsebene. Ursache und Runtimegate bleiben
`CAUSE_NOT_PROVEN` beziehungsweise `FAIL`. Schritt 13 ist mit der Annahme von
ADR 0034 abgeschlossen: ADR 0034 ersetzt ADR 0033 formal, übernimmt alle nicht
ausdrücklich korrigierten Regeln aus ADR 0033 und ADR 0032 und bewahrt ADR 0033
mit bytegleichem Hauptteil ab `## Kontext` als historische Entscheidungsebene.
Schritt 14 ist mit der Annahme von ADR 0035 abgeschlossen: ADR 0035 ersetzt ADR
0034 formal, ADR 0034 bleibt mit bytegleichem Hauptteil ab `## Kontext`
historische Entscheidungsebene und alle nicht ausdrücklich korrigierten Regeln
aus ADR 0034, ADR 0033 und ADR 0032 gelten fort. Schritt 15 ist mit der
getrennten netzwerkfreien Effects-as-Data-Foundationimplementierung und ihrer
fokussierten Suite abgeschlossen. Schritt 16 hielt den damaligen
ADR-0036-Vorschlag fest; die ausdrückliche Annahme durch Jan am 2026-09-12
gehört zu Schritt 20, eine Adapterimplementierung fehlt weiterhin. Die K2-Korrektur ist
ausgearbeitet und im begrenzten R1–R4-Dokumentationsscope geprüft; K4 setzt
`D_K4` voraus. Schritt 17 ist im begrenzten R1–R4-Scope abgeschlossen; Schritt
18 ist mit unabhängigem Review und Jans Annahme von ADR 0037 abgeschlossen.
Schritt 19 ist implementiert, geprüft, unabhängig mit gebundenem PASS
reviewt und durch Jan unverändert committet. Der Foundationabgleich aus
Schritt 20 ist dokumentiert, sein unabhängiger Dokumentreview mit gebundenem
PASS abgeschlossen und Jans anschließende ausdrückliche ADR-0036-Annahme
erfolgt. Die anschließende Arraydescriptor-Korrektur ist unabhängig geprüft
und durch Jan unverändert committet; der Load-/Hashabgleich ist dokumentiert.
Sein unabhängiger Dokumentreview der acht neuen Rohbytefassungen steht aus;
bei Erfolg folgt Jans manueller Dokumentationscommit. Erst danach kommen
Adapterimplementierung und Adaptertests als neu gebundener, ausdrücklich
beauftragter netzwerkfreier Slice in Betracht.
Jeder sichtbare Diagnose- oder Runtime-Evidence-Lauf bleibt gesperrt und
benötigt zuvor zusätzlich eine getrennt angenommene handlegebundene Windows-
Prozessbaum- und Pfadcleanupfähigkeit.
Der lokale Browser-End-to-End-`syncTest` bleibt ein weiterer getrennter
Folgeslice und darf erst nach dem Runtime-`PASS` komponiert werden.
Globale/systemweite Missbrauchs-, Parallelitäts-, Zeit- und
Ressourcenbegrenzung für den lokalen Pfad folgt erst nach diesem lokalen
Browser-End-to-End-Pfad. Provider bleiben außerhalb.

Implementiere keine spätere Phase vorzeitig, sofern die Aufgabe dies nicht
ausdrücklich verlangt und die dafür notwendige Architekturentscheidung nicht
dokumentiert wurde.

## Aktueller Scope für v0.3.0

Der zusätzliche angenommene, noch nicht umgesetzte Produktumfang ist in
[ADR 0041](docs/decisions/0041-isolated-local-same-origin-sync-test.md) begrenzt.
Die nachfolgenden Bestandsverträge beschreiben weiterhin den bisherigen Code;
das neue Serving- und Transportprofil ist kein Implementierungsnachweis.

Die implementierte `SyncContract Foundation` bleibt der reine
transportneutrale Contract-Kern für Version `1.0`, die Aktion `syncTest` und den
kanonischen Handler `SyncAgent`. Der Request besitzt exakt die sechs Felder
`version`, `action`, `source`, `requestId`, `timestamp` und `payload`;
`requestId` ist verpflichtend, beginnt mit `req_`, und `payload` ist exakt `{}`.
Erfolgreiche Responses sind auf `dataOrigin: "synthetic"` begrenzt; das ist nur
eine Vertragsklassifikation und kein Herkunfts- oder Datenschutzbeweis.
Unbekannte Felder, Versionen, Aktionen und Quellen werden fail-closed
abgelehnt.

Die implementierte `SyncService Foundation` stellt
`createSyncService({ syncTransport, generateRequestId, getCurrentTimestamp })`
mit einer eingefrorenen API, die exakt `runSyncTest` bereitstellt. Die Methode
ist immer Promise-basiert, akzeptiert keine Argumente und besitzt keinen
generischen Aktions- oder Payloadpfad. Sie löst zuerst
`syncTransport.sendSyncRequest` genau einmal sicher auf; bei fehlender, nicht
funktionaler oder werfend aufgelöster Methode werden Generator und Clock nicht
ausgewertet. Erst danach erzeugt sie `requestId` und `timestamp` über
kontrollierte Composition-Dependencies, verwendet standardmäßig
`req_ + crypto.randomUUID()` ohne schwächeren Fallback und baut einen frischen
Request mit exakt sechs Feldern und einem exakt leeren `payload`. Generator und
Clock werden dabei jeweils exakt einmal ausgewertet. Erst nach vollständiger
Requestvalidierung wird die Portmethode höchstens einmal aufgerufen. Transport-
und interner Korrelationsrequest sind getrennte, tief eingefrorene Snapshots.

Der einzige Port dieses Slices ist
`syncTransport.sendSyncRequest(syncRequest)`. Sein Rückgabewert bleibt
unvertrauenswürdige Eingabe. Der Service erzeugt daraus eine allowlist-basierte
gewöhnliche Datenprojektion und akzeptiert ausschließlich eine mit dem
unveränderten internen Request vollständig validierte normale SyncResponse.
Frühe Gateway-Fehler werden nicht akzeptiert. Eine gültige normale
Contract-Fehlerresponse bleibt eine SyncResponse: Der äußere Service-Result ist
auch dann `ok: true`; der fachliche Erfolg bleibt ausschließlich
`syncResponse.success`. Lokale Servicefehler verwenden den getrennten exakten
Fünf-Felder-Resultvertrag und statische redigierte Fehler. Sie behaupten keine
Verarbeitung durch den `SyncAgent`.

ADR 0028 ersetzt ADR 0027 formal, übernimmt dessen beide Korrekturen
vollständig und lässt alle nicht ausdrücklich geänderten ADR-0026-/ADR-0027-
Regeln fortgelten. ADR 0026 bleibt unverändert direkt durch ADR 0027 ersetzt;
in ADR 0027 wird ausschließlich die Statuszeile auf ADR 0028 aktualisiert, der
Body ab `## Kontext` bleibt bytegleich. ADR 0028 ist angenommen und
implementiert.

Der bestätigte Produktfehler lag ausschließlich an der damaligen Wirefreigabe
des isolierten BrowserSyncTransport: Beide erforderlichen
`validateSyncRequest`-Aufrufe verwenden live manipulierbare
Laufzeitfunktionen. Die terminale Transportprüfung bindet Shape, Freeze und
Snapshotidentität, bestätigt aber nicht unabhängig die festen v1-Werte.
Kontrollierte netzwerkfreie Proben konnten so vertragswidrige Versionen,
Aktionen, Quellen und Request-IDs bis zu Serialisierung, Controller, Timer und
Fetch-Seam gelangen lassen. Die damaligen 1604/1604 Tests bewiesen die
Schließung dieser Lücke nicht. Die nun implementierte feste v1-Wire-Policy
schließt die Transportlücke; der Contractvalidator selbst wurde nicht gehärtet.
Ein realer Browser- oder
Netzwerkpfad und eine Betroffenheit privater Daten oder produktiver Systeme
werden nicht behauptet.

Für die implementierte Wirefreigabe gilt exakt diese Reihenfolge:

```text
descriptorbasierter Snapshot → frischer interner Graph → validateSyncRequest #1 → Deep Freeze → validateSyncRequest #2 → bestehende terminale Shape-/Freeze-Prüfung → neue feste v1-Wire-Policy → Stringify → UTF-8-Encoding → Controller → Timer → Fetch
```

Nur derselbe frische interne Graph erreicht `validateSyncRequest` genau
zweimal. Beide Contractvalidierungen und ihre bestehenden Resultprofile bleiben
notwendig, aber für die Wirefreigabe nicht mehr hinreichend. Ein dritter
Validatoraufruf bleibt verboten. Ausschließlich das frühere absolute Verbot
jeder zusätzlichen transportlokalen Validierung wird für genau eine private,
nicht exportierte feste v1-Wire-Policy unmittelbar vor `JSON.stringify`
ersetzt; jeder weitere generische, importierte oder alternative Validatorpfad
bleibt verboten.

Die Policy liest Properties nur aus dem tief eingefrorenen internen Graphen
über bei Modulevaluation erfasste Intrinsics. Daneben darf sie ausschließlich
die bereits verwendete primitive Referenzzeit als Skalar verwenden; Callerroot
und Callerpayload werden nicht erneut gelesen. Sie verwendet keine live
aufgelösten oder importierten Regex-, Array-, Set-, Map-, Iterator-, String-,
Date-, Number-, Math-, Object-, Reflect- oder Validator-Allowlist-
Oberflächen. Sie bestätigt ausschließlich:

- `version === "1.0"`, `action === "syncTest"` und
  `source === "goldendawn-os"`;
- eine primitive 5 bis 64 UTF-16-Codeeinheiten lange Request-ID mit exaktem
  Präfix `req_`, ASCII-alphanumerischem erstem Folgezeichen und danach nur
  ASCII-alphanumerischen Zeichen, `_` oder `-`;
- einen primitiven Timestamp mit exakt 24 Codeeinheiten, festen Trennzeichen,
  ausschließlich ASCII-Dezimalziffern an allen übrigen Positionen,
  tatsächlicher Datumsvalidität und identischer kanonischer UTC-Rückprojektion
  über erfasste native Date-/Number-/Apply-/Construct-Intrinsics;
- höchstens 300.000 ms Abstand zur bereits verwendeten primitiven
  Referenzzeit;
- exakt sechs normale, aufzählbare, eingefrorene Own-Data-Properties, normale
  Prototypketten, kein `toJSON` und ein exakt leeres normales eingefrorenes
  Payload.

Der Zeitvergleich bestätigt nur interne Konsistenz. Weil Requesttimestamp und
Referenz derzeit identisch sind, beweist er keine unabhängige Frische,
Uhrvertrauenswürdigkeit oder Replayabwehr. Jede Policyabweichung scheitert mit
dem bestehenden statischen Transportfehler vor transportgesteuertem Stringify,
Encoding, Controller, Timer und Fetch. Die Policy verhindert keine eigenen
Nebenwirkungen eines zuvor ausgeführten kompromittierten Same-Realm-
Validator-Hooks; Same-Realm ist keine Sandbox. Eine spätere Version, Aktion
oder Quelle öffnet den Transport nicht automatisch, sondern benötigt eine neue
Entscheidung und einen eigenen Implementierungsnachweis.

Promise- und Hostgrenzen bleiben unverändert: keine freie `.then`-Auflösung,
kein `Promise.resolve` und keine Anwendung der erfassten nativen `then`-Methode
vor vollständig bestandenem Promiseprofil. Der Transport liest, loggt oder
emittiert den fremden Rejectiongrund nicht; sein öffentlicher Methodenfehler
bleibt statisch redigiert. Ein bereits abgelehntes ungültig profiliertes Fetch-,
Read- oder Cleanup-Promise kann später dennoch hostabhängig ein
`unhandledrejection`- beziehungsweise `unhandledRejection`-Ereignis mit seinem
ursprünglichen Grund auslösen. Eintritt, Zeitpunkt, Häufigkeit und
Prozessfortsetzung sind nicht hostübergreifend garantiert. Ein malformed
Cleanup-Promise kann mit öffentlichem Methodenerfolg und getrenntem Hostkanal
zusammenfallen. Produktive Seamwerte müssen das geschlossene native Profil
erfüllen; diese Restgrenze wird später isoliert host- und versionsgebunden
charakterisiert.

Die Content-Length-Entscheidung bleibt unverändert. Eine fehlende oder `null`
Content-Length scheitert vor `content-encoding`, Bodyproperty, Reader und
Chunk. `16.384` bleibt inklusive; deklarierte `16.385` scheitert bereits in
der Headerprüfung. Ein 16.385-Byte-Chunk bei deklarierter Länge 16.384 verletzt
gleichzeitig die deklarierte Restlänge und den absoluten Cap und muss vor
Kopie, weiterer Allokation und weiterem Read abbrechen; er ist kein isolierter
öffentlicher Nachweis nur des absoluten Caps und erlaubt keine Aussage über
Wire-Oktette, Kompression oder Browser-/OS-Allokationen.

Die implementierte ADR-0028-Matrix umfasst Validator-, Descriptor-,
Array-, Regex-, Map-, Iterator-, Date-, Number-, Math-, String-,
Prototypketten-, Constructor-/Species-, Request-ID-, Kalender-, UTC-,
Deadline-, UTF-8-, Coercion-, Content-Length-, Stream- und Promise-/Host-
Mutationen. Jede Ablehnung muss vor transportgesteuertem Stringify, Encoding,
Controller, Timer und Fetch liegen. Die gültige Kontrolle verlangt exakt zwei
Contractvalidatoraufrufe, genau eine Policyprüfung und einen Fetch; ein
temporärer kausaler Mutationstest muss bei neutralisierter oder umgangener
Policy mindestens einen Validatorbypass wieder bis Fetch lassen. Globale
Mutationen laufen seriell mit vollständigem `finally`-Restore; irreversible
Fälle und die Hostcharakterisierung laufen in wegwerfbaren Kindprozessen.

`src/contracts/syncContract.js`, seine Exports, API, Seams, Dependencies,
Endpoint, Caps, n8n-Bundle, Manifest und Generator bleiben unverändert. Die
Verifikation besteht mit 423/423 fokussierten Tests, 466/466 Tests von
SyncService und BrowserSyncTransport, 735/735 Tests der sechs seriellen
Sync-Suites und 1755/1755 Tests der vollständigen seriellen Gesamtsuite bei
`Δ = 151` und jeweils 0 Fehlschlägen, Cancellations, Skips und Todos. Der
Produktions-Build transformiert weiterhin exakt 46 Module; der schreibfreie
`bundle:n8n:check` besteht driftfrei. Tor A wurde anhand der tatsächlichen
Implementierung erneut bestätigt. Der Browsertransport bleibt unkomponiert;
ein Browser-End-to-End-Fluss wurde nicht geschaffen.

ADR 0029 ergänzt ADR 0020 und ADR 0028, operationalisiert die fortgeltenden
ADR-0026-/ADR-0027-Runtimeanforderungen und ersetzt keinen ADR. Das Gesamtgate
bleibt an das vollständige Basistupel `T₀` gebunden; ausschließlich die
Negativvektoren dürfen ihre vorab allowlisteten Deltas `Δ_origin` und
`Δ_redirect` verwenden und müssen danach Restore auf `T₀` sowie Cleanup
belegen. Der genaue Evidence-Record ist in `docs/data-contracts.md` geschlossen
definiert. Der ADR-0029-Entscheidungsslice selbst führte keine Runtimeoperation
aus. Der danach getrennt autorisierte Lauf ist im Record
`chrome-stable-win-01` mit Gesamt-`FAIL` dokumentiert: Gate 6 enthält den
belegten Widerspruch zwischen vollständig beobachteter HTTP-200-Response und
statisch zurückgewiesenem Transport-Promise; Gate 5 sowie die beiden nicht
ausgeführten Negativgates bleiben `UNPROVEN`, Cleanup ist `PASS`. Die Ursache
bleibt `CAUSE_NOT_PROVEN`.

ADR 0033 ersetzte ADR 0032 formal und übernahm dessen nicht ausdrücklich
korrigierte Regeln sowie die fortgeltenden Ergänzungen von ADR 0028 und ADR
0029, ohne die ADR-0020-Produktions-Gateway-Baseline zu ändern. ADR 0034 ersetzt
ADR 0033 formal und übernimmt alle nicht ausdrücklich korrigierten Regeln aus
ADR 0033 und ADR 0032. Beide bleiben historische Entscheidungsebenen; der
Hauptteil von ADR 0033 ab `## Kontext` bleibt bytegleich erhalten. Der separate
`BrowserTransportDiagnosticRecord` behält Schema 1, seine bestehenden
Kardinalitäten und ausnahmslos `causeStatus: CAUSE_NOT_PROVEN`; das
ADR-0029-Gesamtgate bleibt `FAIL`. Weder ADR 0033 noch ADR 0034 noch ADR 0035
implementiert oder autorisiert aus sich heraus Foundation, Adapter oder
Runtimevorgang. Der danach getrennt autorisierte Foundation-Slice ist
implementiert und geprüft. ADR 0036 ist als getrennte dokumentarische
Adaptergrenze nach R1–R4 korrigiert und am 2026-09-12 ausdrücklich durch Jan angenommen; ihre K2-Konstruktion ist im
begrenzten Dokumentationsscope geprüft. Die `D_K4`-Foundationentscheidung ist
durch ADR 0037 angenommen und damals mit 595/595 fokussierten Tests netzwerkfrei
implementiert, unabhängig mit gebundenem PASS geprüft und durch Jan unverändert
committet. Der Foundationabgleich ist dokumentiert; der unabhängige Dokumentreview
seiner gebundenen Vorannahmefassung ist mit PASS abgeschlossen. Die danach
korrigierte Foundation besitzt die aktive 757/757-Baseline; Korrekturreview und
Jans Commit sind abgeschlossen. Der netzwerkfreie Adapter samt Tests wurde
mit PR #70 übernommen. Die alte Diagnose bleibt gesperrt. Für den isolierten
lokalen Same-Origin-`syncTest` gilt ausschließlich die begrenzte Ausnahme
nach ADR 0041 §8.2. Die Anwendungskomposition ist separat zu entscheiden.

Der nachfolgende ADR-0027-Stand bleibt als historische Entscheidungsebene
unverändert dokumentiert.

ADR 0027 ersetzt ADR 0026. Alle nicht ausdrücklich korrigierten Entscheidungen
von ADR 0026 gelten normativ fort, insbesondere die geschlossene Factory- und
Methoden-API, die aritäts- und descriptorbasierten Snapshots, der feste
Loopbackendpoint, die einmalige Validierung vor und nach Deep Freeze, die
geschlossene Serialisierung und RequestInit-Projektion, die Deadline-
Zustandsmaschine, das Response-/Header-/Stream-Profil, Cleanup, UTF-8- und
JSON-Handoff sowie die fortbestehenden Aktivierungsgates.

Für fremde Fetch-, Read- und zulässige Cleanup-Promises ist keine historische
Erzeugungsrealm- oder Subclass-Provenienz beweisbar. Maßgeblich ist deshalb nur
das bei der Übergabe beobachtbare geschlossene Profil: echte native Promise-
Brand, exakt der erfasste lokale Promise-Prototyp und dessen unveränderte Kette
bis `null`, eine leere Own-Key-Menge ohne eigene `constructor`-Property sowie
die unveränderten erfassten Constructor- und Species-Deskriptoren einschließlich
ihrer Identitäten. Ausschließlich die bei Modulevaluation erfasste native
`Promise.prototype.then`-Methode darf mit dem Kandidaten als Receiver
angewendet werden. Ein unveränderter Cross-Realm-Wert scheitert; ein echtes
Cross-Realm-Promise oder eine echte native Promise-Subclass darf in der
Testfixture nach vollständig vor Übergabe erfolgter Umprototypisierung bestehen,
wenn kein beobachtbares fremdes oder Subclass-Merkmal verbleibt. Der Transport
selbst ändert niemals Prototypen. Thenables, Proxies, Fakes, Own-Keys, Symbole,
Accessors, sichtbare Subclass-Prototypen, mutierte Constructor-/Species-
Deskriptoren und freie `.then`-Reads oder `Promise.resolve` bleiben unzulässig.
Eine mutierte globale `.then`-Oberfläche ist dabei ein Hostile-Hook-
Unabhängigkeitsnachweis: Die ersetzte Property wird weder frei gelesen noch
aufgerufen; die erfasste Methode bleibt autoritativ. Das äußere Transport-
Promise wird weiterhin mit dem erfassten lokalen Konstruktor erzeugt.

Für Streamchunks gelten analog echte `Uint8Array`- und Backing-`ArrayBuffer`-
Brands, die exakten erfassten lokalen Prototypen und vollständigen Ketten sowie
ein fester, nicht geteilter, nicht resizable, nicht detached Buffer und eine
positive sichere ByteLength innerhalb aller Caps. Nur View oder nur Buffer
umzuprototypisieren genügt nicht; eine vollständig fixtureseitig
umprototypisierte echte fremde View samt ihrem echten Backing-Buffer darf bei
vollständig passendem Profil bestehen. Der Transport ändert auch hier keine
Prototypen und kopiert akzeptierte Bytes unmittelbar in seinen tatsächlich
lokalen, eigenen Zielbuffer. Spätere Änderungen der Quelle wirken sich nicht
auf diese Kopie aus. Dieses Profil begründet weder Herkunft noch Identität,
Vertrauen, Authentisierung oder Datenschutz.

Der private produktive Browser-Request-Cap bleibt unverändert bei 65.536 Bytes;
Byte 65.537 scheitert weiterhin vor Controller, Timer und Fetch. Er ist jedoch
keine öffentlich erreichbare Version-1-Verhaltensgrenze: Der größte gültige
kanonische Requestbody umfasst exakt 193 UTF-8-Bytes, davon 129 feste Bytes und
höchstens 64 ASCII-Zeichen für die gesamte `requestId` einschließlich `req_`.
Eine 65 Zeichen lange `requestId` scheitert bereits an der Contractvalidierung
vor Stringify, Encode, Controller, Timer und Fetch. Diese private Browsergrenze
bleibt von der realen Gateway-Raw-Wire-Grenze 65.536/65.537 Bytes und der
öffentlich erreichbaren Browser-Response-Grenze 16.384/16.385 Bytes getrennt.

Die spätere Unit-Suite muss deshalb einen gültigen 193-Byte-Request bis exakt
einen Fetch führen und die 65-Zeichen-ID früh ablehnen. Zusätzlich muss sie in
temporären, anschließend entfernten Quellkopien die Caps 193 und 192 verwenden:
193 besteht, 192 scheitert, und Entfernung, Umgehung oder ein falscher
Vergleichsoperator macht den Gegenbeweis rot. Das beweist nur Verdrahtung,
inklusive Vergleichssemantik und die Position vor Nebenwirkungen, nicht eine
öffentlich erreichbare 65.536/65.537-Requestkante. Cross-Realm-Regressionsfälle
verwenden `node:vm`, native Intrinsics und kontrollierte Doubles, laufen seriell,
stellen globale Mutationen in `finally` wieder her und besitzen weder reale
Netzwerk-/Browserzugriffe noch Skips oder Todos.

Der erste Implementierungsversuch wurde vor jeder Dateiänderung beendet;
Working Tree, Index und beide geplanten Zielpfade blieben unverändert. Es gab
keinen Browser-, Netzwerk- oder Gatewayzugriff. Die beiden Korrekturen schließen
unbeweisbare beziehungsweise unerreichbare Nachweisforderungen, keine
Produktlücke; sie führen keine API, Dependency oder neuen Seam ein. Transport,
Unit-Suite, `src/main.js`-Komposition und Browser-End-to-End-Fluss fehlen
weiterhin. Kein Runtime-, Provider-, n8n-, Cloud-, Privatdaten- oder
Aktivierungsgate wird geöffnet.

Der nach dieser Entscheidung getrennt ausgeführte Implementierungsslice setzt
den Vertrag nun ausschließlich in `src/transports/browserSyncTransport.js` und
`tests/browserSyncTransport.test.js` um. Die geschlossene Factory- und
Methoden-API, der descriptorbasierte einmalige Requestsnapshot, der feste
Loopbackendpoint, die zweimalige Validierung desselben frischen tief
eingefrorenen Requestgraphen, die geschlossene Serialisierung und
RequestInit-Projektion, die First-Terminal-Owner-Deadline, die erfasste native
Promisebeobachtung, das fail-fast Response-/Headerprofil, der begrenzte
Streamcopy in einen eigenen lokalen Buffer sowie der strikte UTF-8-/JSON-
Handoff sind mutationswirksam geprüft. Der gültige 193-Byte-v1-Request erreicht
exakt einen Fetch-Seam-Aufruf; die 65-Zeichen-ID scheitert vor Serialisierung
und Nebenwirkungen. Temporäre bereinigte Quellkopien mit Caps 193 und 192
belegen ausschließlich die private Request-Cap-Verdrahtung. Die öffentliche
Responsekante 16.384/16.385 Bytes bleibt davon getrennt geprüft.

Der Transport bleibt importinaktiv, verändert keine fremden Prototypen und ist
weder in den `SyncService` noch in `src/main.js` komponiert. Alle Tests verwenden
ausschließlich kontrollierte Doubles; es gab keinen realen Browser-, Netzwerk-
oder Gatewayzugriff. Das nächste Gate ist ausschließlich der getrennte reale,
kontext- und versionsgebundene PNA/LNA-/Mixed-Content-Runtimenachweis. Die
weiter oben erhaltenen Absätze zum gestoppten ersten Versuch bleiben als
Entscheidungshistorie unverändert maßgeblich für dessen damaligen Zustand.

Der folgende ADR-0026-Vertragstext bleibt als historischer, durch ADR 0027
ersetzter Stand unverändert dokumentiert. Bei Konflikten gilt allein ADR 0027:

Der durch ADR 0026 entschiedene, aber noch nicht implementierte
**Browser SyncTransport Contract** plant ausschließlich
`src/transports/browserSyncTransport.js` mit dem einzigen Export
`createBrowserSyncTransport`. Die Factory liefert eine frische gewöhnliche und
eingefrorene API exakt mit `{ sendSyncRequest }`. Die Methode besitzt genau
einen formalen Parameter, akzeptiert exakt ein Argument und gibt immer sofort
ein echtes natives Promise zurück. Falsche Arity endet vor
Argumentinspektion, Dependencyzugriff oder -aufruf, Timer oder Netzwerk als
statisch redigierte Rejection. Import und Factory starten keine Request- oder
Runtimeverarbeitung; die Factory prüft und erfasst nur synchron ihre
Composition-Funktionen, ohne sie aufzurufen.

Bei Modulevaluation werden die benötigten Reflection-, Apply-, Freeze-, JSON-,
Typed-Array-Buffer-/ByteLength-/Kopier-, ArrayBuffer-Brand-/ByteLength-/
optionalen Resizable-, Encoder-/Decoder-Prototypmethoden und
Plattformdefaults privat erfasst. Für Promise werden insbesondere der native
Same-Realm-Konstruktor, `Promise.prototype`, die `then`-Methode,
`Symbol.species`, die ursprünglichen Own-Deskriptoren von
`Promise.prototype.constructor` und `Promise[Symbol.species]`, die
Species-Getteridentität sowie die vollständigen Promise-/Object-Ketten bis
`null` erfasst; ein bloß erfasster Konstruktor schützt nicht vor einer später
ersetzten Prototypmethode. `createBrowserSyncTransport()` mit null Argumenten
prüft und verwendet die erfassten Browserdefaults. Ein explizites
`createBrowserSyncTransport(undefined)`, zusätzliche Argumente oder fehlende
beziehungsweise unbrauchbare Defaults sind statische Factoryfehler. Bei genau
einem Composition-Argument werden dessen vollständige Own-Key-Menge einmal und
die vier erforderlichen Deskriptoren in fester Reihenfolge je einmal erfasst.
Zulässig ist nur ein gewöhnliches exaktes Vier-Felder-Own-Data-Record aus
`fetchRequest`, `createAbortController`, `setDeadlineTimer` und
`clearDeadlineTimer`; Accessors, Symbole, Zusatzfelder, partielle Shapes,
Reflection-Throws und nicht funktionale Werte ergeben denselben statischen
`TypeError("Ungültige BrowserSyncTransport-Komposition.")`. Danach wird keine
Composition-Property erneut gelesen.

Die Seams werden ausschließlich als
`fetchRequest(fixedEndpoint, freshRequestInit)`, `createAbortController()`,
`setDeadlineTimer(onDeadline, 5000)` und
`clearDeadlineTimer(timerHandle)` mit `undefined` als Receiver aufgerufen.
Andere Seams sind unzulässig. Endpoint, Deadline und Größenlimits bleiben feste
private Modulwerte. Der Transport garantiert höchstens einen Fetch-Seam-Aufruf
mit der festen URL und dem geschlossenen Argumentgraphen, nicht die interne
Netzwerkwirkung einer bösartigen injizierten Funktion. Der produktive
Defaultpfad verwendet die erfasste native Browserfunktion.

Der einzige Zielendpoint ist exakt
`http://127.0.0.1:8787/api/sync-test`. `localhost`, IPv6, relative oder
auflösungsabhängige URLs, Discovery, Redirect, Fallback und Zielwerte aus UI,
Request, Payload, Query, DOM, Storage oder Environment sind ausgeschlossen.
Der spätere Browserfluss verlangt deshalb ausdrücklich
`GOLDENDAWN_SYNC_GATEWAY_PORT = '8787'`; die weiterhin getrennte
`GOLDENDAWN_SYNC_GATEWAY_ALLOWED_ORIGIN` muss exakt der tatsächlichen lokalen
Frontend-Origin entsprechen. Der Transport setzt keine Origin; `Origin`,
`Host` und `Content-Length` bleiben browserverwaltet.

Nach bestandener Arity entsteht mit erfasster Reflection genau ein
autoritativ descriptor-basierter Requestsnapshot in dieser beobachtbaren
Reihenfolge: vollständige Root-Own-Key-Menge einmal, Rootprototyp einmal, dann
die sechs Deskriptoren `version`, `action`, `source`, `requestId`, `timestamp`,
`payload` je einmal. Die Payloadidentität stammt ausschließlich aus dem
erfassten `payload`-Descriptor; anschließend folgen Payload-Own-Keys einmal und
Payloadprototyp einmal. Zulässig sind nur die sechs Stringkeys, aufzählbare
Own-Data-Properties und ein exakt leeres gewöhnliches Payloadrecord. Symbole,
Accessors, Zusatz- oder fehlende Keys, Descriptor-Throws und widersprüchliche
Beobachtungen werden abgelehnt. Danach wird keine Caller- oder Payloadproperty,
kein Key, Descriptor oder Prototyp erneut gelesen.

Ausschließlich die fünf erfassten primitiven Strings erzeugen einen vollständig
frischen disjunkten Sechs-Felder-Requestgraphen mit frischem leerem Payload. Der
Snapshot bleibt nur die interne Reflectionmenge und ist kein Requestobjekt.
Nur derselbe frische Graph ist Validatorinput: genau einmal vor und genau
einmal nach seinem Deep Freeze mit derselben Snapshot-`timestamp`-Referenz.
Caller, Callerpayload oder ein zweites Snapshotobjekt erreichen den Validator
nie; es gibt weder dritten Aufruf noch Alternativpfad. Die Differenz null beweist nur interne
Konsistenz, keine unabhängige Frische, Uhrzeit oder Replayabwehr; die operative
Frischeprüfung bleibt Aufgabe der Gatewaygrenze und es gibt keine Browserclock.
Der Callergraph wird weder verändert noch eingefroren.

Vor Serialisierung werden Root und Payload terminal auf exakte Own-Data-Shape,
exakte gewöhnliche Prototypketten bis `null`, tatsächlichen Frozen-Zustand,
fehlende eigene `toJSON`-Properties, einen unveränderten
`Object.prototype` ohne eigenes `toJSON` und fehlende fremde verschachtelte
Identitäten geprüft. Danach folgen genau ein erfasster `JSON.stringify`-Aufruf
ohne Replacer, ein primitiver String, genau ein Aufruf der erfassten
`TextEncoder.prototype.encode`-Methode mit richtigem Receiver, eine echte
brand- und prototypgeprüfte `Uint8Array` und die Grenze 65.536/65.537 Bytes.

Erst nach dieser erfolgreichen Serialisierung wird pro zulässigem Aufruf der
Controller genau einmal erzeugt; Signal und Abortmethode werden je genau
einmal kontrolliert aufgelöst und mit dem Controller als erforderlichem
Receiver gespeichert. Das Signal bleibt ein opaker fremder Wert: Der Vertrag
prüft weder Typ, Brand noch Ownership und friert es nicht ein.

Der Fetch-Argumentgraph besteht aus einem frischen tatsächlich eingefrorenen
Null-Prototyp-RequestInit mit exakt `method`, `mode`, `credentials`, `cache`,
`redirect`, `referrerPolicy`, `keepalive`, `headers`, `body`, `signal` und
einem getrennten frischen tatsächlich eingefrorenen Null-Prototyp-Headersrecord
mit ausschließlich `Content-Type: application/json; charset=utf-8`. Die festen
Werte bleiben `POST`, `cors`, `omit`, `no-store`, `error`, `no-referrer` und
`keepalive: false`; Body ist nur der einmal erzeugte String und Signal nur die
einmal erfasste Controller-Signalidentität. Das Freeze des RequestInit begründet
keine Ownership- oder Freezegarantie für das Signal. Es gibt weder Cookie,
Authorization, Caller-Signal, Retry, Redirect, Fallback noch zweiten Versuch.

Die event-loop-basierte 5.000-ms-Deadline gilt nur für die asynchrone Fetch-
und Response-Stream-Phase. Sie präemptiert weder synchrone UTF-8-Decodierung
noch `JSON.parse` und ist bei blockiertem Eventloop keine harte Echtzeitgrenze.
Vor Timer und Fetch werden ausschließlich die bereits erfassten Controller-,
Signal- und Abortwerte weiterverwendet und nicht erneut aufgelöst. Die
Zustandsmaschine `active → success | transportFailure | deadline` besitzt genau
einen ersten terminalen Owner. Ein synchron während `setDeadlineTimer`
feuernder Callback gewinnt, Fetch bleibt nullmal und ein anschließend
zurückgegebener Handle wird einmal best effort gelöscht. Timerthrow ohne
vorherige Deadline scheitert vor Fetch. Unmittelbar vor dem tatsächlichen
Fetch-Seam-Aufruf wird `fetchStarted` gesetzt. Jeder danach gewinnende
`transportFailure`- oder `deadline`-Pfad abortiert den Controller höchstens
einmal nicht blockierend mit richtigem Receiver, einschließlich synchronem
Fetchthrow, ungültigem Promiseprofil, Rejection, Non-200, Redirect, falscher
finaler URL, falschem Response-Typ, Responsegetter-/Snapshot-, Header-, Body-,
`getReader`-/Methodenauflösungs-, Reader-, Chunk-, Cap-, EOF-, Release-, UTF-8-,
JSON- oder Handoff-Fehler. Vor Fetch und bei Erfolg bleibt Abort nullmal. Nach Readerübernahme
kommen Cancel und Release je höchstens einmal hinzu; vorher wird keine
Body-Cleanupmethode aufgelöst. Timer-Clear erfolgt pro Handle genau einmal;
Cleanup wartet nicht und erzeugt weder zweiten Abschluss noch Fetch.

Unmittelbar vor jeder Anwendung der erfassten `Promise.prototype.then`-Methode
auf Fetch-, Read- oder zulässige Cleanup-Promises werden ohne fremden Hook der
exakte Same-Realm-Promiseprototyp, eine leere Own-Key-Menge ohne eigene
`constructor`-Property, die unveränderte Prototypkette, der ursprüngliche
`Promise.prototype.constructor`-Datendescriptor mit Konstruktoridentität sowie
der ursprüngliche `Promise[Symbol.species]`-Accessordescriptor mit
Species-Getteridentität geprüft. Erst danach läuft die erfasste Methode mit
richtigem Receiver. `Promise.resolve`, freie `.then`-Reads, fremde Thenables,
Proxies und Subclassen sind unzulässig. Alle kontrollierten Settlementhandler
fangen beherrschte Throws, prüfen bei späten Settlements zuerst den terminalen
Zustand und geben auf jedem Pfad ausschließlich primitives `undefined` zurück;
kein Folgepromise assimiliert einen fremden Handlerrückgabewert.

Nach Fetch werden `status`, `redirected`, `url`, `type`, `headers`, `body` in
dieser Reihenfolge jeweils genau einmal gelesen und sofort geprüft; ein Fehler
liest alle späteren Felder nullmal. Non-200 stoppt nach `status`, liest weder
Header noch Bodymethode und führt nur zum Post-Fetch-Abort. `headers.get` wird
einmal aufgelöst; `content-type`, `content-length`, `content-encoding` werden
jeweils nur nach bestandener Vorprüfung gelesen und sofort geprüft. Erst danach
wird `body` gelesen. Verlangt werden der exakte JSON-/UTF-8-Type, eine
kanonische vorzeichenlose ASCII-Dezimalzahl bis 16.384 und ein
browserexponierter Encodingwert exakt `null`.

`Content-Encoding` ist nicht CORS-safelisted und wird vom aktuellen Gateway
nicht zusätzlich exponiert. `null` bedeutet daher nur „im gefilterten
Browserheadersobjekt nicht sichtbar“, nicht nachgewiesene Wire-Abwesenheit oder
fehlende Browserdekompression; ein exponierter nicht-null-Wert scheitert. Das
Cap zählt browserexponierte, möglicherweise bereits decodierte Bytes, und die
Gleichheit von browserexponierter Content-Length und kopierten Bytes bleibt nur
ein enger Gateway-Kompatibilitätscheck, kein allgemeiner Kompressions- oder
Wire-Oktett-Beweis. Gateway und CORS-Header bleiben unverändert. Ein
beweiskräftiger sichtbarer Encodingnachweis benötigt einen neuen Gateway-/CORS-
Entscheidungsslice.

`body.getReader` sowie `reader.read`, `cancel`, `releaseLock` werden je einmal
aufgelöst und stets mit richtigem Receiver verwendet. Reads sind strikt
seriell. Für jedes Read-Result werden Prototyp und Own-Key-Menge einmal erfasst;
die Keysequenz muss exakt `value`, `done` sein. Danach folgen die Deskriptoren
je einmal in der anderen festen Reihenfolge `done`, `value`; anschließend
zählen nur Snapshotwerte. Zulässig ist nur ein gewöhnlicher exakter Own-Data-
Record. Bei `done: false` ist `value` eine echte brandgeprüfte, nicht
unterklassifizierte `Uint8Array` mit exaktem Prototyp und sicherer positiver
Ganzzahl-ByteLength. Null Länge scheitert nach genau diesem Read ohne Kopie oder zweiten
Read; Abort und Readercleanup folgen. Bei `done: true` ist `value` exakt
`undefined`. Accessors, Zusatzkeys und malformed Chunks sowie beobachtbare
Proxy-Traps oder Snapshotinkonsistenzen werden abgelehnt.

Die backing-buffer-Identität wird ausschließlich über die erfasste native
Typed-Array-Buffer-Intrinsic mit dem Chunk als richtigem Receiver ermittelt:
Sie muss einen echten Same-Realm-`ArrayBuffer` mit exakt erfasstem
`ArrayBuffer.prototype` ergeben, nicht
geteilt, nicht growable, nicht detached und, sofern prüfbar, nicht resizable.
`SharedArrayBuffer`, Growable SharedArrayBuffer, Proxy, fremder Buffer,
malformed Buffer und ein falscher Bufferprototyp scheitern. ByteLength und
Kopie verwenden ausschließlich erfasste Typed-Array-/ArrayBuffer-Intrinsics.
Genau ein eigener fester, nicht geteilter Zielbuffer bis 16.384 Bytes wird angelegt. Zwischen letzter Bufferprüfung und
sofortiger Kopie liegt kein fremder Hook; die Chunkidentität bleibt nicht bis
zur Decodierung erhalten. Byte 16.385 stoppt vor Kopie, weiterer Allokation
oder weiterem Read. Weil jeder akzeptierte Nicht-EOF-Chunk mindestens ein Byte
beiträgt, gibt es höchstens 16.384 solcher Reads und keine Nullchunk-
Microtask-Starvation. Sauberer EOF verlangt exakte Längengleichheit,
`cancel` nullmal und `releaseLock` genau einmal; Fehler und Deadline verwenden
Cancel/Release höchstens einmal nicht blockierend best effort; Throws und
zulässige native Cleanup-Rejections werden konsumiert.

Nach sauberem EOF und normalem Release wird die Deadline deaktiviert und der
Timer vor der synchronen Terminalphase einmal gelöscht. Danach folgen genau
eine erfasste `TextDecoder.prototype.decode`-Anwendung mit richtigem Receiver,
`fatal: true`, `ignoreBOM: true` und sichtbarer U+FEFF-BOM sowie genau ein
erfasstes `JSON.parse` ohne Reviver oder Normalisierung. Vor unmittelbarem
Promise-Fulfillment müssen Object- und Arrayroots exakt die erfassten
Prototypketten bis `null` besitzen; `Object.prototype` und `Array.prototype`
dürfen kein eigenes `then` besitzen. Ein top-level eigenes `then` ist nur als
nicht aufrufbare Own-Data-Property zulässig. Accessor-, callable oder geerbte
kompromittierte Formen ergeben statischen Transportfehler.

Nur der einmal geparste, weiterhin unvertrauenswürdige Wert erfüllt den
Transport. Semantische Responsevalidierung, Korrelation und Projektion bleiben
beim SyncService. Jeder beherrschte Methodenfehler rejected ausschließlich mit
dem statischen tief eingefrorenen Profil
`{ code: "BROWSER_SYNC_TRANSPORT_FAILED", message: "Der lokale Browser-SyncTransport ist fehlgeschlagen." }`
ohne fremde URL, Header, Body, Bytes, Sentinel-, Timer-, Dependency- oder
Exceptiondetails und ohne Console, Logging, Storage, Persistenz oder
Telemetrie. Transportrejections werden `transportFailed`; parsebares malformed
oder nicht korreliertes `200`-JSON wird ausschließlich `invalidResponse`; eine
vollständig gültige fachliche Contract-Fehlerresponse bleibt eine normale
SyncResponse.

Der Anwendungscode sendet keine Cookies, Credentials, Authorization,
anwendungsseitigen Referrer, privaten Payloads oder Providersecrets. Der
Browser kann dennoch `Origin`, `User-Agent`, `Accept`, `Accept-Language`,
`Sec-Fetch-*`, Client Hints und PNA-/LNA-Preflightmetadaten senden; der Prozess
auf Port 8787 kann sie beobachten. `omit` und `no-referrer` beweisen keine
Metadatenfreiheit oder Datenschutz. Private Module und Vaults bleiben außerhalb.

Vor Browserkomposition oder End-to-End-Fluss ist ein separat freigegebener,
an Betriebssystem, Browser und Version, tatsächliche GoldenDawn-Origin und
festen Loopbackendpoint gebundener Runtime-PASS für CORS/Preflight, PNA/LNA,
lokale Netzwerkberechtigung, Secure Context/Mixed Content, Erreichbarkeit,
Redirectverhalten, finale URL, Response-Typ sowie sichtbare und blockierte
Responseheader, Browserunterschiede und nötige Benutzerfreigaben erforderlich.
Ein `PASS` bleibt kontext- und versionsgebunden und ist keine allgemeine
Browsergarantie. Benötigt der Browser neue
PNA-/LNA- oder CORS-Header beziehungsweise eine Berechtigung, bleibt die
Komposition geschlossen und ADR 0020/0026 benötigen einen neuen Slice; es gibt
keinen Fallback auf `localhost`, HTTPS, Proxy, Remote oder Cloud.

Tor A klassifiziert nur diesen aktuellen reinen Dokumentationsslice vorläufig
als Nicht-KI. Vor Merge der späteren Implementierung werden tatsächlicher Code,
Browser-APIs, Dependencies und Datenflüsse erneut auf fehlende Modelle,
modell-, lern- oder statistikbasierte Inferenz, Training, Lernen oder
Adaptieren, Provider/Workflows, private Payloads, Telemetrie, Persistenz und
fachliche Nebenwirkungen geprüft. Browserkomposition und menschliche Interaktion
benötigen nochmals ein eigenes vollständiges Gate. Die spätere netzwerkfreie
Unit-Suite ist verbindlich unter `tests/browserSyncTransport.test.js`
dokumentiert und deckt die exakte Reflectionfolge, genau zwei Validatoraufrufe
auf demselben frischen Graphen, Promise-Constructor/Species und ausschließlich
`undefined` liefernde Handler, Nullchunk-Fortschritt, native
`value`-/`done`-Keyfolge, feste nicht geteilte ArrayBuffer, einheitlichen
Post-Fetch-Abort, fail-fast Response-/Headerzahlen, die gefilterte
Content-Encoding-Semantik, UTF-8/JSON/Handoff, Redaction und
Serviceintegration mutationswirksam ab. Sie wird in diesem Slice nicht
implementiert und führt keine echten Netzwerkrequests aus.

Der implementierte Slice `SyncGateway Request Boundary Foundation` stellt
`createSyncGatewayRequestBoundary({ generateGatewayRequestId,
getCurrentTimestamp })` mit einer eingefrorenen gewöhnlichen API, die exakt die
synchrone Methode `processSyncRawBody` bereitstellt. Die Methode akzeptiert
exakt ein Argument. Fehlende oder zusätzliche Argumente werden ohne
Argumentinspektion, Größenprüfung, Parsing, Clock- oder Generatorzugriff als
statischer lokaler `invalidInvocation`-Result abgelehnt. Jeder Boundary-Result
besitzt exakt `ok`, `status`, `syncRequest`, `gatewayErrorResponse` und
`error`; lokale Boundary-Fehler sind keine SyncContract-Responses.

Bei exakt einem Argument wird der unveränderte Wert zuerst mit
`validateSyncRawBodySize` geprüft. Nur ein bestandener String wird exakt einmal
mit nativem `JSON.parse(rawBody)` ohne Reviver geparst. Der unveränderte
Parsed-Wert muss den bestehenden geschlossenen SyncContract vollständig
bestehen, bevor descriptor-basiert eine neue Sechs-Felder-Projektion mit
frischem exakt leerem Payload entsteht. Projektion und finaler tief
eingefrorener Snapshot werden mit derselben höchstens einmal erfassten
Referenzzeit erneut validiert. Es gibt weder Trimmen, Reparatur oder
Normalisierung noch einen Stringify-/Parse-Roundtrip, Merge oder eine
Bereinigung zusätzlicher Felder vor der maßgeblichen Validierung. Native
doppelte JSON-Membernamen folgen der Last-Key-Wins-Semantik von `JSON.parse`;
Duplikatfreiheit oder kanonisches JSON werden nicht behauptet.

Beherrschte Eingabeablehnungen erzeugen pro Aufruf eine vollständig validierte,
defensive und tief eingefrorene frühe Gateway-Fehlerresponse mit einer neuen
kontrollierten `gateway_`-ID, `action: null`, `handledBy: null`,
`processedBy: []` und statischem `durationMs: 0`. Die Zuordnung lautet:
`rawBodyTooLarge` zu `PAYLOAD_TOO_LARGE`, anderer regulärer Raw-Body-Fehler zu
`VALIDATION_ERROR`, Parser-Throw zu `INVALID_JSON`, alleiniger
`unsupportedVersion`- beziehungsweise `unknownAction`-Fehler zu
`UNSUPPORTED_VERSION` beziehungsweise `UNKNOWN_ACTION` und jedes sonstige oder
gemischte Requestfehlerbild zu `VALIDATION_ERROR`. Ein
`invalidReferenceTimestamp` sowie unerwartete Clock-, Generator-, Builder-,
Projektions-, Freeze- oder Validatorfehler führen statisch redigiert zu
`boundaryFailed` und nie zu einer Gateway-Response. `FORBIDDEN`,
`SERVICE_UNAVAILABLE` und `INTERNAL_ERROR` werden an dieser Grenze nicht
erzeugt.

Clock und Generator sind vertrauenswürdige Same-Realm-Composition-
Dependencies. Für einen akzeptierten Request oder eine ausgegebene
Gateway-Fehlerresponse wird die Clock exakt einmal ausgewertet. Der Generator
wird nur für eine tatsächlich benötigte Ablehnung exakt einmal verwendet; sein
Defaultpfad ist ausschließlich `gateway_ + crypto.randomUUID()` ohne
schwächeren Fallback. Beobachtbare Exceptions werden redigiert, bereits
ausgelöste Seiteneffekte können aber nicht verhindert oder rückgängig gemacht
werden. Deep Freeze ist keine Sandbox.

Der implementierte isolierte **Local Model-free SyncAgent Core** stellt
`createSyncAgent({ getCurrentTimestamp = defaultUtcClock } = {})` bereit. Die
Factory liefert eine frische gewöhnliche und eingefrorene API mit exakt
`{ processSyncRequest }`. Die synchrone Methode besitzt genau einen formalen
Parameter, akzeptiert exakt ein Argument und liefert bei jedem beherrschten
Aufruf einen frischen, tief eingefrorenen Vier-Felder-Result
`{ ok, status, syncResponse, error }`.
Lokale Fehler verwenden ausschließlich die statischen Profile
`invalidInvocation`, `syncRequestRejected` und `agentFailed`; sie sind keine
SyncContract-Responses und enthalten weder Request-ID noch Validator-,
Dependency- oder Exceptiondetails.

Unmittelbar nach den Imports erfasst das Modul bei erfolgreicher Evaluation
private Referenzen auf `Object.freeze`, `Object.isFrozen`,
`Object.getPrototypeOf`, `Object.getOwnPropertyDescriptor`, `Object.hasOwn` und
`Reflect.ownKeys` sowie die gewöhnliche `Object.prototype`-Identität. Die
erfassten Reflection-Referenzen verwendet ausschließlich der terminale
Verifier für Factory-API, Errorrecords sowie Failure- und Success-Results; die
Freeze-Referenz friert diese Records ein und die Frozen-Referenz prüft sämtliche
tatsächlichen Frozen-Zustände. Der terminale Verifier verwendet weder live
aufgelöste `Object.*`-/`Reflect.*`-Methoden noch Array-Prototypmethoden oder
Iteratoren. Er bestätigt descriptor-basiert gewöhnlichen Prototyp, exakte Own
Keys, ausschließlich aufzählbare Dateneigenschaften, feste Werte,
erforderliche Identitäten und den tatsächlichen Freeze-Zustand. Eine nach dem
Import ersetzte globale terminale Reflection-, Freeze- oder Frozen-Funktion
kann deshalb keine mutable oder korrumpierte terminale API, keinen solchen
Errorrecord und keinen solchen Result erzeugen.

Bei genau einem Argument wird die Clock exakt einmal als primitiver String
erfasst. Eine ungültige Referenzzeit hat `agentFailed`-Vorrang. Der unveränderte
Callerwert wird zuerst validiert. Erst danach entsteht descriptor-basiert ein
gewöhnlicher Sechs-Felder-Request mit frischem exakt leerem Payload; er wird
validiert, tief eingefroren und final erneut mit derselben Referenzzeit
validiert. Die private Allowlist enthält ausschließlich `syncTest`. Die daraus
neu erzeugte Erfolgsresponse verwendet `handledBy: "SyncAgent"`,
`dataOrigin: "synthetic"`, leere `warnings`, statisches ungemessenes
`durationMs: 0` und `processedBy: ["SyncAgent"]`; sie wird gegen den stabilen
internen Request validiert, tief eingefroren und final erneut validiert. Der
Kern übernimmt keine Caller-Record- oder Arrayidentität und verändert oder
friert den Callergraphen nicht.

Die internen Request- und Response-Prüfungen lösen ihre Reflection weiterhin
live auf; auch ihre Freezes lösen `Object.freeze` live auf. Ihren tatsächlichen
Freeze-Zustand prüft ausschließlich die beim Import erfasste
`Object.isFrozen`-Referenz. Jeder beobachtete interne Reflection- oder Freeze-
Throw, Freeze-No-op, jede Mutation oder andere Inkonsistenz führt statisch
redigiert zu `agentFailed`.

Der Modulimport startet keine Verarbeitung. Die Factory ruft die aufgelöste
Clockfunktion nicht auf und startet selbst weder I/O, Timer, Netzwerk,
Listener, IPC noch einen Providerpfad. Ihre Parameterdestrukturierung löst
jedoch die vertrauenswürdige Composition-Property `getCurrentTimestamp` auf;
ein Accessor oder Proxy im übergebenen Container kann deshalb während der
Factory-Erzeugung ausgeführt werden oder werfen. Das liegt außerhalb des
Methoden-Resultvertrags. Erst `processSyncRequest` mit exakt einem Argument
ruft die aufgelöste Clockfunktion genau einmal auf. Der Kern liest PromptVault,
LearningHub, LichtwaldLog und GoldenDawn-Vault nicht, protokolliert nichts und
besitzt keine Provider-, Modell-, Workflow-, Persistenz- oder Toolwirkung.

Nicht garantiert werden bereits vor der Modulevaluation kompromittierte
Primordials, veränderter Modulcode oder lexikalische Bindungen, eine
kompromittierte JavaScript-Engine, OOM oder Prozessabbruch sowie beliebig
koordinierte Manipulation sämtlicher Reflection-Intrinsics. Same-Realm-
Ausführung und Deep Freeze sind keine Sandbox; beobachtete Proxy-, Projektions-,
Freeze- oder Revalidierungsinkonsistenzen stoppen statisch redigiert
fail-closed.

Der durch ADR 0025 entschiedene und nun implementierte Kompositionsvertrag
verbindet ausschließlich im bestehenden Gateway-Prozess den von der Boundary
akzeptierten defensiven Request mit genau einer in
`server/startLocalSyncGateway.js` erzeugten und als erforderliche HTTP-Factory-
Dependency injizierten SyncAgent-Instanz. Die HTTP-Factory besitzt keinen
versteckten Agentendefault; `syncAgent.processSyncRequest` wird bei der
Komposition genau einmal sicher aufgelöst. Eine fehlende, nicht funktionale
oder werfend aufgelöste Methode verhindert den Serveraufbau vor dem Listener.
Boundary-Factory und Boundary-Default bleiben unverändert, die öffentliche
Gateway-API exakt `{ start, stop }` und der Agent ohne eigenen Lifecycle.

Ausschließlich die exakte defensive Boundary-Requestidentität darf den Agenten
synchron, mit genau einem Argument und pro akzeptiertem Requestpfad höchstens
einmal erreichen. Raw Bytes, Raw Body, Parsed-JSON-Original, Header, Origin,
HTTP-/Socketobjekte, Fehlerresults, Gateway-Fehlerresponses, Secrets und private
Modulwerte enden vorher. Es gibt keinen Retry, Fallback, dynamische Aktion oder
Handlerregistry. Das Gateway verwendet weder `await` noch `Promise.resolve` und
assimiliert oder löst keine Promises beziehungsweise Thenables auf. Ein echter
Promise, ein Result mit zusätzlicher eigener `then`-Property oder ein
anderweitig malformed Result scheitert an der exakten Resultform. Eine
geerbte oder nur über einen Proxy-`get`-Trap virtuell angebotene `then`-
Property wird nicht eigens gelesen und bestimmt den synchronen Kontrollfluss
nicht; eine portable universelle Proxy-/Thenable-Erkennung sowie
Parallelitäts- oder Exactly-once-Garantien werden nicht behauptet.

Das Agentenresultat bleibt unvertrauenswürdig. Nur der exakte tief eingefrorene
ADR-0024-Erfolg `{ ok: true, status: "syncResponseCreated", syncResponse,
error: null }` ist zulässig. Seine unveränderte normale SyncResponse wird gegen
denselben Boundary-Request geprüft, erst danach descriptor-basiert ohne fremde
verschachtelte Identitäten in einen frischen gewöhnlichen Zehn-Felder-
Responsegraphen des festen synthetischen `syncTest`-Erfolgsprofils projiziert,
erneut validiert, tief eingefroren, auf Freeze geprüft, final revalidiert und
genau einmal serialisiert. Dafür erfasst `server/localSyncGatewayHttpServer.js`
bei erfolgreicher Modulevaluation mindestens `Object.prototype`,
`Array.prototype`, `Object.getPrototypeOf`,
`Object.getOwnPropertyDescriptor`, `Object.hasOwn`, `Object.freeze`,
`Object.isFrozen`, `Reflect.ownKeys`, `Array.isArray` und `JSON.stringify`.
Terminale Projektion, Shape-, Prototype-, Freeze- und `toJSON`-Prüfung sowie
Vorabserialisierung verwenden nur diese erfassten Referenzen. Nach der letzten
möglicherweise unvertrauenswürdigen Reflection müssen Records und Arrays exakt
die erfassten Prototypen, ausschließlich erlaubte Own-Data-Properties und
frische verschachtelte Werte besitzen sowie über die erfasste Frozen-Referenz
weiterhin tatsächlich eingefroren sein. Danach bestätigt die erfasste
`Object.getPrototypeOf`-Referenz exakt
`capturedGetPrototypeOf(capturedArrayPrototype) === capturedObjectPrototype`
und anschließend
`capturedGetPrototypeOf(capturedObjectPrototype) === null`. Terminal zulässig
sind ausschließlich `Response-Record → capturedObjectPrototype → null` und
`Response-Array → capturedArrayPrototype → capturedObjectPrototype → null`;
eine allgemeinere oder dynamisch erweiterbare Kette wird nicht akzeptiert.
Erst nach beiden Identitätsprüfungen werden der erfasste `Array.prototype` und
danach der erfasste `Object.prototype` auf eine eigene `toJSON`-Property
geprüft. Erst dann wird ohne weiteren absichtlichen untrusted Hook die erfasste
Serialisierungsfunktion exakt einmal angewendet.

Eine Kettenabweichung wird vor Responsebesitz erkannt, ruft die erfasste
Erfolgsserialisierung nullmal auf, serialisiert den kompromittierten Graphen
nicht und ergibt ausschließlich das bereits materialisierte statische
`500 gatewayFailed`, ohne fremden Body, Sentinel, Exceptiontext oder zweite
Response. Throw, ein Rückgabewert mit `typeof !== "string"` oder eine andere
terminale Inkonsistenz führt ebenfalls mit dem bereits materialisierten
statischen Profil vor Responsebesitz zu `500 gatewayFailed`. Post-import
ersetzte globale Serialisierungs-, Reflection-, Freeze- oder Frozen-Funktionen
beeinflussen diese Grenze nicht; vor
Modulevaluation kompromittierte Primordials oder Modulcode,
Enginekompromittierung, OOM und Prozessabbruch bleiben außerhalb der Garantie.
Same-Realm und Deep Freeze sind keine Sandbox. Das Gateway bleibt alleiniger
HTTP-, Header-, CORS-, Serialisierungs-, Socket- und Cleanup-Owner.

Ein exakter Erfolg ergibt HTTP `200` ausschließlich mit der defensiven
normalen SyncResponse. Agentenfehler, Throws, echte Promises, Results mit
zusätzlicher eigener `then`-Property oder anderweitig malformed Results,
ungeeignete Responses sowie Projektions-,
terminale Shape-/Prototype-/Freeze-/`toJSON`-, Revalidierungs- oder
Vorabserialisierungsfehler ergeben statisch `500 gatewayFailed`; sie werden
nicht als neue `400`-, `502`-, `503`- oder `504`-Profile offengelegt. Der frühere
statische `503 upstreamUnavailable`-Pfad ist aus der HTTP-Implementierung
entfernt.

Der Implementierungsslice prüft mutationswirksam post-import ersetztes
globales `JSON.stringify`, installierte eigene `Object.prototype.toJSON`- und
`Array.prototype.toJSON`-Properties sowie ein durch unvertrauenswürdige
Reflection zwischen beide erfassten Prototypen eingeschobenes Objekt mit
`toJSON` und privatem Test-Sentinel. Bei dieser Mutation bestehen die direkten
Response-Prototyp- und Own-`toJSON`-Prüfungen weiterhin; ausschließlich die neue
Kettenprüfung führt vor Responsebesitz statisch zu `500 gatewayFailed`, ruft
die Erfolgsserialisierung nullmal auf und leakt weder Sentinel, fremden Body
noch Exceptiontext; eine zweite Response entsteht nicht. Die saubere Kontrollprobe
bestätigt die exakte Array-Prototypkette bis `null` und genau einen erfassten
Erfolgsserialisierungsaufruf. Globale Instrumentierungen laufen mit
`concurrency: false` und vollständigem Restore der ursprünglichen
Prototypkette, globalen Funktionen und Descriptoren im `finally`; Tests und
Kompositionscode sind umgesetzt.

Der enge Phase-0-/EU-Tor-A-Nachweis aus ADR 0025 ordnet ausschließlich diesen
bei demselben stabilen Request und Clockwert deterministischen, modell-,
provider-, workflow- und credentialfreien Slice vorläufig als Nicht-KI ein.
Er verwendet kein Modell, keine modell-, lern- oder statistikbasierte Inferenz,
kein Training, Lernen oder Adaptieren, sondern ausschließlich fest
programmierte Validierungs-, Projektions-, Korrelations- und Mappingregeln.
Das Inhalts-Payload ist bestimmungsgemäß exakt leer; der Pfad greift nicht auf
PromptVault, LearningHub, LichtwaldLog oder GoldenDawn-Vault zu und verarbeitet
oder überträgt bestimmungsgemäß keine privaten Inhalte. `source`, `requestId`
und `timestamp` bleiben jedoch Metadaten, die private Bedeutung codieren
können; Contract und leeres Payload beweisen weder semantische Nicht-Privatheit
noch Datenschutz. Diese Arbeitshypothese ist keine Rechtsberatung, keine
Klassifikation von GoldenDawn OS insgesamt oder späteren Agenten/Providern und
kein Compliance-Siegel. Browsertransport, menschliche
Interaktion, Modell, Provider, Workflow, neue Aktion, nicht leeres oder
privates Payload, Tool, Nebenwirkung, Logging, Persistenz, Telemetrie, Hosting,
Nutzung durch andere oder Zweckänderung lösen eine neue Tor-A-Prüfung aus;
Phase 1 bis Phase 3 bleiben offen. `Agent`, Determinismus und
`dataOrigin: "synthetic"` sind keine gesetzlichen Klassifikations-, Herkunfts-
oder Transparenznachweise.

`validateSyncRawBodySize` begrenzt weiterhin nur die berechnete UTF-8-Länge
eines bereits allozierten JavaScript-Strings. ADR 0020 ergänzt davor die
separate lokale Raw-Wire- und HTTP-Foundation. Ihr importseitig inaktiver
Node-Prozess startet nur mit `npm run gateway:local`, liest ausschließlich
`GOLDENDAWN_SYNC_GATEWAY_PORT` und
`GOLDENDAWN_SYNC_GATEWAY_ALLOWED_ORIGIN`, bindet unveränderlich an
`127.0.0.1` und bedient nur `/api/sync-test`. Port `0` bleibt auf die direkt
injizierte Testfactory begrenzt; `npm run dev` startet keinen Listener.

Das lokale Gateway behandelt den Browsercaller als nicht authentisiert und
unvertrauenswürdig. Es unterstützt ausschließlich HTTP/1.1. HTTP/1.0 wird mit
dem statischen `invalidHttpRequest`-Profil abgelehnt, bevor Raw-Header
projiziert, ein Decoder erzeugt oder die Boundary aufgerufen wird. Danach prüft
es das exakte Request-Target, den zum gebundenen Port passenden `Host`, `POST`
beziehungsweise einen engen `OPTIONS`-Preflight, die exakte Origin-Allowlist,
relevante Raw-Header-Duplikate, Content-Type, Content-Encoding und Framing
fail-closed. `CONNECT`, Upgrades und Erwartungen umgehen die Policy nicht. CORS
spiegelt nur die konfigurierte erlaubte Origin und erlaubt keine Credentials.
Loopback und CORS ersetzen weder Identität noch Authentisierung oder
Autorisierung; Rate Limits bleiben geplant.

Bei gebundenem Port `80` sind ausschließlich die Host-Autoritäten
`127.0.0.1` und explizit `127.0.0.1:80` zulässig. Für jeden anderen Port gilt
ausschließlich die exakte Form `127.0.0.1:<port>`.
Die Node-Option `requireHostHeader: false` zentralisiert die Hostprüfung, ohne
diese Pflicht oder Allowlist zu lockern: Nodes vorgezogene automatische
HTTP/1.1-Hostantwort ist deaktiviert. Im ansonsten regulären Requestpfad,
sofern keine frühere fail-closed Target- oder Sonderpfadablehnung greift,
durchlaufen regulär parsebare fehlende, doppelte oder falsche Hostwerte zuerst
Admission und anschließend unter dem eigenen Response-Owner die
Raw-Header-Policy. Sie enden im statischen `invalidHttpRequest`-Envelope mit
kontrolliertem `Content-Length`. Die Option öffnet keinen akzeptierenden Pfad;
Decoder und Boundary bleiben unberührt.
Eine mutationswirksame Pipeline-Regressionsprüfung deaktiviert dafür Nodes
Requestlimit, beobachtet bei hostlosem HTTP/1.1-`OPTIONS` plus gültigem POST
exakt zwei Anwendungsereignisse und kein `dropRequest` und lässt trotzdem weder
Decoder noch Boundary zu. Die eigene Response besitzt höchstens eine
Statuszeile und enthält keine privaten Marker.

`Content-Length` ist nur ein frühes Signal. Die HTTP-Schicht importiert die
kanonische 65.536-Byte-Konstante, zählt tatsächlich gelieferte Bytes und hält
höchstens 65.536 Bytes im Anwendungsbuffer. Ab Byte 65.537 folgen weder
Zusammenfügung noch Decode oder Boundary-Aufruf. Ein vollständig empfangener
zulässiger Body wird genau einmal mit
`TextDecoder('utf-8', { fatal: true, ignoreBOM: true })` decodiert. Ungültiges
oder unvollständiges UTF-8 wird fail-closed abgelehnt. Eine gültige BOM bleibt
als U+FEFF erhalten, wird weder entfernt noch repariert und folgt damit der
bestehenden Parsersemantik. Es gibt kein `setEncoding`, keine Chunkdecodierung,
Normalisierung, Trim- oder Reparaturstufe und keinen zweiten JSON-Parser.
Ausschließlich der resultierende primitive String gelangt exakt einmal an die
bestehende Boundary.

Eine kontrollierte Boundary-Ablehnung wird mit HTTP `400` ausschließlich als
deren validierte frühe Gateway-Fehlerresponse serialisiert. Lokale HTTP- oder
Boundaryfehler verwenden eine getrennte statische Envelope. Bei einem
akzeptierten Request erreicht ausschließlich die defensive Boundary-
Requestidentität den injizierten SyncAgent synchron und höchstens einmal. Nur
der vollständig geprüfte, frisch projizierte und terminal abgesicherte
synthetische `syncTest`-Erfolg endet mit HTTP `200`; jeder beherrschte Fehler
dieser Agentengrenze endet statisch redigiert mit HTTP `500`. Die
Requestprojektion wird weder gespiegelt noch extern weitergesendet. Pro
physischem Socket darf genau ein Anwendungs- oder Raw-Socket-Pfad
den Responsebesitz übernehmen. Nach dieser Übernahme schreibt `clientError`
keine zweite Response. Jeder Raw-Socket-Pfad versucht seine statische Antwort
best effort zu senden, fängt asynchrone Schreibfehler redigiert ab und zerstört
den Socket anschließend zuverlässig; eine
Kollision mit bereits beanspruchtem Responsebesitz schreibt nichts mehr und
zerstört den Socket unmittelbar. Das gilt auch gegenüber halb offenen Clients,
die nach der serverseitigen Antwort weiter Bytes senden.

Eine factory-lokale Request-Admission pro physischem Socket ist vom
Response-Owner getrennt. `request`, `checkContinue` und `checkExpectation`
durchlaufen dieses Gate als ersten Anwendungsschritt. Nur der erste Request
wird zugelassen; jedes Folgeereignis beansprucht den terminalen Response-Owner,
pausiert und zerstört den Socket ohne zweite Response, bevor HTTP-Version,
Headerprojektion, Decoder oder Boundary ausgewertet werden.
Diese Reihenfolge ist mutationswirksam belegt: Der erste gültige HTTP/1.1-Raw-
Body erreicht Decoderfactory, Decode und Boundary jeweils exakt einmal. Ein
zweites reguläres oder Expect-Ereignis liest `rawHeaders` kein einziges Mal und
endet mit terminaler Response beziehungsweise terminalem Socket. Globale
Instrumentierungen laufen mit `concurrency: false` und werden im `finally`
vollständig restauriert.

Die feste Produktionspolicy verwendet `5.000` ms Headerzeit, `10.000` ms
Requestzeit, `10.000` ms Socket-Inaktivität und einen festen
`connectionsCheckingIntervalMs` von `100`. Bei responsivem Eventloop werden
Header- und Requestfrist daher spätestens im nächsten, höchstens `100` ms
späteren Prüftakt erkannt; Eventloop- oder Betriebssystem-Scheduling kann den
tatsächlichen Verbindungsabschluss zusätzlich verzögern. Die enge
Factory-Testinjektion `useTestTimeoutPolicy: true` ist nur zusammen mit
`port: 0` zulässig und verwendet unveränderlich `250`/`500`/`500`/`25` ms für
Header, Request, Socket und Prüftakt. Sie ist über keine Runtime- oder
Umgebungsvariable erreichbar; jeder Produktionspfad behält die festen Werte.
Das separate Admission-Gate setzt das Ein-Request-Limit primär durch.
`maxRequestsPerSocket: 1` und der explizite synchrone `dropRequest`-Handler
bleiben Defense-in-Depth: Ein von Node verworfener pipelinierter Folgerequest
beansprucht den terminalen Response-Owner, zerstört den physischen Socket und
erzeugt weder eine zusätzliche Node- noch Gateway-Response.

Ein Serverfehler nach erfolgreichem Start verwirft `boundPort` sofort, setzt
den Lifecycle fail-closed auf fehlgeschlagen, schließt den Listener defensiv
und zerstört alle verfolgten Sockets. Operative Guards verhindern danach jede
weitere Request-, Decoder- oder Boundary-Verarbeitung; Fehlerdetails und
interne Exceptions werden weder gespiegelt noch geloggt. Die Factoryoption
`onFatal = () => {}` ist ein payloadloser, höchstens einmal aufgerufener
Kompositionskanal; synchrone Throws und zurückgegebene Rejections werden
vollständig konsumiert, während die eingefrorene öffentliche API exakt
`{ start, stop }` bleibt. Der Prozesseinstieg entfernt nach diesem Signal seine
Signalhandler, setzt `process.exitCode = 1`, versucht die Bereinigung
idempotent und gibt genau einmal ausschließlich
`Das lokale SyncGateway wurde nach einem internen Serverfehler beendet.` aus.
Auch Startfehler verwenden denselben irreversiblen Cleanup-Pfad mit verworfenem
Port, best-effort geschlossenem Listener und zerstörten Sockets. Nach einem
synchronen Close-Throw folgt genau ein Retry; bleibt er werfend, wird der
Listener dereferenziert und der Prozesseinstieg versucht zusätzlich `stop`.
Der Listening-Handler schließt den vollständigen Zugriff auf `server.address()`
einschließlich des jeweils einmaligen Lesens von `address` und `port` in diesen
Pfad ein. Ein werfender Getter führt redigiert zu `startFailed`, lässt
`start()` nicht offen und ruft `onFatal` nicht auf.
Ein erfolgreicher Start akzeptiert nur einen gemeldeten Safe-Integer-Port von
`1` bis `65535`. Für einen angeforderten Produktionsport ist exakte
Übereinstimmung erforderlich; Factory-Port `0` akzeptiert jeden tatsächlich
gebundenen Port in diesem Bereich. Gemeldete Werte `0`, `-1`, `65536` oder ein
abweichender gültiger Produktionsport führen ebenfalls vollständig zum
statischen Startfehler-Cleanup ohne `onFatal`.
Endliche Grenzen
und Anwendungsbuffer sind dennoch kein Schutz vor bereits durch Node,
Betriebssystem oder Netzwerkstack allozierten Bytes und kein vollständiger
DoS-Schutz.

ADR 0023 schließt den durch ADR 0019 vorgesehenen direkten Cloudpfad des lokalen
Gateways als Zieltopologie. Hinter dem lokalen `SyncAgent` werden ausschließlich
zwei konzeptionelle Klassen späterer capability-spezifischer Ports vorgesehen:
`ModelProvider` und `WorkflowProvider`. Dieser Entscheidungsslice definiert
weder JavaScript-Signaturen, Methoden, Schemas noch Dateien dafür. Ein
gemeinsamer generischer Port wie `execute`, frei wählbare Endpoints oder
Requestpfade für beliebige Modelle, Prompts, Workflows, Tools oder Agenten sind
nicht vorgesehen. Provider, Modell, Workflow, Endpoint und Umgebung werden nur
durch vertrauenswürdige lokale Composition festgelegt, niemals durch Browser-
oder Requestwerte oder durch Modelloutput.

Die GoldenDawn-seitige Kopie späteren Credentialmaterials liegt ausschließlich
in der vertrauenswürdigen Laufzeitkonfiguration oder Secretverwaltung des
konkreten serverseitigen Adapters auf GD-WS01. Sie gelangt niemals in
SyncRequest, SyncResponse, Agentenresultat, Browser- oder `VITE_*`-
Konfiguration, Storage, URL, Repository, GoldenDawn-Vault, Workflow-Export,
Testfixture, Screenshot oder Anwendungslog. Falls eine später gesondert
entschiedene Authentisierung providerseitiges Prüf- oder Credentialmaterial
benötigt, liegt dieses ausschließlich im Credential-/Secret-Store des
Providers. Die lokale Adapterkopie und das providerseitige Prüfmaterial sind
getrennte Vertrauens- und Betriebsgrenzen. Eine Providerablage beweist weder
Redaction noch Retention oder Nichtweitergabe. Same-Realm-Komposition ist keine
Sandbox und wird nicht als technische Secret-Isolation überbehauptet.

Ein späterer OpenAI-Adapter benötigt vor Aktivierung mindestens einen eigenen
Adapter- und Datenschutzslice, eine dedizierte GoldenDawn-seitige
Credentialkopie in seiner vertrauenswürdigen Laufzeitkonfiguration oder
Secretverwaltung auf GD-WS01, feste Modell- und Endpoint-Allowlists, explizite
Datenminimierung,
endliche Timeouts sowie Request-, Response- und Kostenlimits. Redirects und
automatische Retries bleiben im ersten Slice aus; jeder Output wird lokal
vollständig validiert. Tools oder autonome Aktionen sind im ersten Modellslice
ausgeschlossen, und externe Verarbeitung sowie Retention werden bewusst
entschieden. Ein lokaler Modelladapter benötigt mindestens eine kontrollierte
Modellquelle mit Integritätsbindung, keine automatischen Downloads oder
Telemetrie, Ressourcen-, Zeit- und Antwortgrenzen und dieselbe lokale
Outputvalidierung wie ein Cloudmodell. Keiner dieser Adapter ist durch ADR 0023
autorisiert.

Auch ein n8n-Adapter bleibt gesperrt. Als späterer `WorkflowProvider` dürfte er
nur einen vom lokalen `SyncAgent` neu erzeugten und minimierten Request
erhalten; ursprüngliche Browserbytes, Browserheader, URL, Query und
Originalserialisierung erreichen n8n niemals. `Raw Body` ist damit kein
erforderlicher Beweis für ursprüngliche Browserbytes und darf nicht als solcher
dargestellt werden. Der bekannte Header-Authentication-/Execution-Data-Befund
aus ADR 0022 bleibt ein Blocker, entscheidet aber keine Authentisierungslösung.
Header Authentication, Bearer-Secret, konkreter Headername, JWT, HMAC,
asymmetrisches Verfahren, Credentialformat und Rotationsmechanismus bleiben
offen. Ein langlebiges wiederverwendbares Header-Secret darf ohne neue positive
Authentisierungs- und Execution-Data-Entscheidung nicht aktiviert werden.

ADR 0023 autorisiert weder Cloudzugriff noch Tenantmessung. Vor jeglicher
Vorbereitung oder Ausführung einer neuen n8n-Tenantmessung müssen ein neuer
n8n-Adapter-ADR angenommen und eine neue adapterbezogene Evidenz-Schemaversion
festgelegt sein. Erst danach benötigen die Anlage eines temporären Workflows,
ein Wegwerfcredential, jeder einzelne synthetische Test-URL-One-shot sowie der
vorab definierte Cleanup und die Entfernung der Cloudartefakte jeweils eine
eigene ausdrückliche Freigabe. Jede Supportanfrage ist unabhängig davon separat
freizugeben; sie darf eine spätere Entscheidung vorbereiten, autorisiert aber
weder Workflow, Credential, Tenantvorbereitung oder -ausführung,
Adapteraktivierung noch Productionlauf. Ohne angenommenen neuen ADR und
festgelegte neue Schemaversion gibt es keinen Workflow, kein Credential und
keinen Test-URL-Verkehr. Ein Production-URL-Runner oder -Messpfad existiert
nicht. Evidence-Schema 1 bleibt unverändert mit
`stableOssCompatibility: FAIL`, `productionUrlMeasurementStatus: UNPROVEN`,
`activationDecision: FAIL` und ohne `overallGate`. Test- oder Production-
Webhook, Credential, Workflow und Tenantmessung bleiben außerhalb dieses
Slices. Header Authentication wäre keine Bodysignatur, TLS kein Replay- oder
Idempotenzschutz. Falls eine spätere private oder schreibende Aktion eine
Bodysignatur benötigt, wird sie über die exakten relevanten Raw Bytes und
Header vor Decodierung und Parsing entschieden.

Der abgeschlossene Generated-n8n-Boundary-Bundle-Slice umfasst ausschließlich
den deterministischen lokalen Generator
`scripts/n8n/generateSyncGatewayBoundaryBundle.js`, den kleinen Entry
`scripts/n8n/syncGatewayBoundaryBundleEntry.js`, das eingecheckte
menschenprüfbare Artefakt
`artifacts/n8n/syncGatewayRequestBoundary.bundle.js`, sein deterministisches
SHA-256-Manifest und die zugehörigen Generator-, Reproduzierbarkeits-,
Integritäts-, Snapshot-/ABA-, Outputpfad-, Paritäts- und Mutationstests. Die
einzigen fachlich kanonischen Quellen bleiben `src/contracts/syncContract.js` und
`src/gateways/syncGatewayRequestBoundary.js`. Der Entry ist eine kleine
explizit gepflegte, manifestierte nichtfachliche Glue- und Quelldatei; der
Generator ist gepflegtes Repository-Tooling. Ausschließlich Bundle und
Manifest sind reproduzierbar generierte Derivate. `npm run
bundle:n8n:generate` aktualisiert beide Dateien, während `npm run
bundle:n8n:check` ausschließlich im Speicher vergleicht und bei Drift ohne
Projektschreiboperation fehlschlägt.

Die lockfile-gebundene Vite-/Rolldown-Ausgabe verwendet `strict: true` und
`attachDebugInfo: "none"`, sodass keine potenziell pfadabhängigen
`//#region …`-/`//#endregion`-Direktiven erzeugt werden. Der Generator prüft
den exakten Modulgraphen sowie die vollständige erwartete Wrapperform und
entfernt fail-closed nur den bekannten deklarativen Wrapper. Fachlicher Code
wird nicht textuell nachbearbeitet. Contract, Boundary und Entry werden jeweils
exakt einmal über sichere FileHandles gelesen. SHA-256 und Vite-Virtualmodule
stammen aus demselben danach unveränderlichen In-Memory-Snapshot; der Build
liest die Live-Quellen nicht erneut. Ein ABA-Wechsel kann deshalb nicht
unbemerkt andere Build- als Manifestbytes verbinden.

Nach seinem statischen Header sind die Artefaktbytes selbst ein direkt
bindbares Expression-IIFE ohne Top-Level-`var` oder Globalmutation.
`"use strict";` ist der erste Prolog im IIFE-Body und kein Top-Level-Statement;
nach dem Ausdruck folgt kein separates Semikolon-Statement. Das Artefakt kann
unverändert unmittelbar hinter `const boundaryBundle =` eingesetzt werden. Es
benötigt zur Laufzeit weder ESM- noch CommonJS-Imports, führt beim Laden keinen
Request aus und liefert exakt die eingefrorene API
`{ createSyncGatewayRequestBoundary }`. Die erzeugte Factory behält die
bestehende Clock- und Gateway-ID-Injektion und liefert exakt die eingefrorene
API `{ processSyncRawBody }`. Der Slice erfindet keine n8n-Inputstruktur und
implementiert keinen Browser-SyncTransport, Cloud- oder n8n-Transport,
öffentlichen Webhook, operativen `SyncAgent`, n8n-Workflow, Secret, Credential,
Header-Authentisierung, Autorisierung, Signaturprüfung, Rate Limit, Retry,
Replay-, Idempotenz- oder Deduplizierungsschicht, Persistenz, Requestlogs,
Telemetrie, AgentHub- oder AutomationHub-UI und keine `src/main.js`-
Komposition. PromptVault, LearningHub und LichtwaldLog bleiben lokal und werden
weder gelesen noch exportiert. Das n8n-Artefakt bleibt von der lokalen
ADR-0025-Komposition getrennt und unkomponiert. Ein explizit gestarteter lokaler
Gateway kann den leeren synthetischen `syncTest` zwar nun mit HTTP `200`
beantworten; da weiterhin kein Browser- oder Cloudtransport komponiert ist,
existiert kein externer Datenfluss. Paketversion `0.2.2`, Tag `v0.2.2` und
neuestes
veröffentlichtes Release `v0.2.2` bleiben unverändert.

Die implementierte lokale **n8n Cloud Ingress & Runtime Evidence Gate
Foundation** aus ADR 0022 besteht ausschließlich aus
`scripts/n8n/n8nCloudIngressProbe.js`,
`scripts/n8n/n8nCloudIngressProbeObserver.js`,
`tests/n8nCloudIngressProbe.test.js` und
`docs/evidence/n8n-cloud-ingress-runtime-evidence.template.json`. Sie trennt
dokumentierte Plattformgarantien, Beobachtungen in einem exakt gepinnten
offiziellen OSS-Quellstand, Messungen im konkreten Tenant und workflowseitig
nicht beobachtbare Provider-/Ingress-Eigenschaften. Diese Evidenzklassen dürfen
einander nicht ersetzen. Vektor- und variable Messgates besitzen exakt `PASS`,
`FAIL` oder `UNPROVEN`; `FAIL` hat Aggregationsvorrang. Selbst ein vollständiger
Test-URL-Tenantmessstatus `PASS` öffnet keinen Planungsschritt. ADR 0022
ergänzte und blockierte ADR 0019, ersetzte ihn aber nicht. ADR 0023 nimmt die
geforderte Neubewertung nun formal vor und ersetzt ADR 0019, ohne einen
Evidence-Befund zu löschen oder in `PASS` umzudeuten.

Öffentlicher Referenzpunkt ist das offizielle Stable-Release
[`n8n@2.35.4`](https://github.com/n8n-io/n8n/releases/tag/n8n%402.35.4) am
Commit `d2ce3c084c228622c2ffe7c245d25870430e18a9`. Dessen
[Body-Reader](https://github.com/n8n-io/n8n/blob/d2ce3c084c228622c2ffe7c245d25870430e18a9/packages/cli/src/middlewares/body-parser.ts)
setzt für `Content-Encoding: gzip` Gunzip und für `deflate` Inflate vor
`req.rawBody`; das zugehörige Wire-Byte-Gate ist `FAIL`. `br` fällt in dieser
Funktion zwar in den unveränderten Defaultpfad, ist dadurch aber weder als
Cloud- noch als Tenantgarantie bewiesen. Die
[Header Authentication](https://github.com/n8n-io/n8n/blob/d2ce3c084c228622c2ffe7c245d25870430e18a9/packages/nodes-base/nodes/Webhook/utils.ts)
entfernt den erfolgreich verglichenen Wert nicht aus `req.headers`, und der
[Standard-Webhook-Output](https://github.com/n8n-io/n8n/blob/d2ce3c084c228622c2ffe7c245d25870430e18a9/packages/nodes-base/nodes/Webhook/Webhook.node.ts)
reicht diese Header in Runtime-Execution-Daten weiter; auch dieses Teilgate ist
`FAIL`. Das resultierende aktuelle Aktivierungsgate ist `FAIL`. Da kein
Cloudrequest ausgeführt wurde, bleibt die konkrete Tenantmessung unabhängig
davon `UNPROVEN`.

Der commitgebundene
[`test-webhooks.ts`-Quellanker](https://github.com/n8n-io/n8n/blob/d2ce3c084c228622c2ffe7c245d25870430e18a9/packages/cli/src/webhooks/test-webhooks.ts)
dient ausschließlich der Inspektion des getrennten Test-Webhook-Lifecycles;
aus ihm werden keine nicht dokumentierten Symbol-, Zeilen- oder
Tenantgarantien abgeleitet.

Die feste Probe-Registry besitzt exakt 32 synthetische Vektoren. Sie
deckt gültiges und ungültiges JSON, ASCII, Mehrbyte- und Vierbyte-UTF-8, BOM,
NFC/NFD, CRLF/Whitespace, NUL, vier ungültige UTF-8-Sequenzen,
65.535-/65.536-/65.537-Byte-Grenzen einschließlich Mehrbytegrenzfall,
fehlendes beziehungsweise `identity`-/`gzip`-/`deflate`-/`br`-Encoding,
komprimierte Expansion über 65.536 Bytes, fehlende/falsche/korrekte/doppelt
gleiche Header Authentication sowie beide Reihenfolgen des widersprüchlichen
Doppelheaders und `Content-Length`-/Chunked-Framing ab. Der alte
`auth-duplicate-conflicting` entfällt; verbindlich sind
`auth-duplicate-conflicting-correct-first-wrong-last` und
`auth-duplicate-conflicting-wrong-first-correct-last`. Alle Auth-Bodies sind
identisch, absent/identity und `Content-Length`/Chunked teilen jeweils exakt
denselben Body, die Größenfixtures sind A-Präfix-kompatibel und die
`gzip`-/`deflate`-/`br`-Payloads besitzen denselben dekomprimierten Sentinel;
der Expansionsvektor bleibt getrennt. Es werden nur feste
synthetische Bytes verwendet;
PromptVault, LearningHub und LichtwaldLog werden nicht gelesen.

Der kanonische und vorgesehene Operator-Laufweg für einen One-shot ist
`npm run probe:n8n:cloud:test -- --vector <probeId>`; das Paket-Script bindet
intern exakt `node scripts/n8n/n8nCloudIngressProbe.js --run`. Import, bloße
Factory-Erzeugung, Produktions-Build, Dev-Server und `bundle:n8n:check` binden
keinen Real-HTTPS-Transport. Ein direkter CLI-Lauf verlangt unverändert
`--run` und exakt eine allowlist-validierte `--vector`-Option. Tests verwenden
ausschließlich Doubles und für den echten HTTP/1.1-Wirenachweis kontrolliertes
TCP-Loopback auf `127.0.0.1`, nie einen externen Endpoint.
Endpoint und Wegwerfsecret werden ausschließlich aus
`GOLDENDAWN_N8N_CLOUD_PROBE_ENDPOINT` und
`GOLDENDAWN_N8N_CLOUD_PROBE_SECRET` gelesen; das Secret ist kein CLI-Argument.
Der Runner akzeptiert nur HTTPS ohne URL-Userinfo, Query oder Fragment und
ausschließlich kanonische Test-URL-Pfade der Form
`/webhook-test/<segment>[/<segment>…]`. Jedes nicht leere Suffixsegment besteht
nur aus ASCII-Buchstaben, Ziffern, Bindestrich oder Unterstrich.
Prozentkodierungen, rohe oder kodierte Backslashes, Steuerzeichen, leere
Segmente sowie `.` und `..` werden vor der Transportauflösung abgelehnt. Der
Runner verwendet eine feste 5.000-ms-Deadline und höchstens 16 KiB
Responsebytes, folgt keinen Redirects und führt keine automatischen Retries
aus. Nach vollständiger Argument-, Konfigurations- und ID-Validierung sendet
ein Lauf genau einen Vektor in genau einem Request und stoppt. Vor jedem
weiteren Vektor muss der Operator den Test-Webhook manuell neu registrieren
beziehungsweise in Listening versetzen. Sweep, Autoregister und Production-
URL-Runner oder -Messpfad existieren nicht. Die Factory besitzt nur einen
explizit injizierten Transport; Real-HTTPS wird ausschließlich im CLI-Adapter
nach vollständiger Vorvalidierung gebunden.

Der importfreie Code-Node-Observer verwendet ausschließlich die offiziell
dokumentierte API
[`this.helpers.getBinaryDataBuffer(itemIndex, binaryPropertyName)`](https://docs.n8n.io/build/code-in-n8n/cookbook/code-node/get-the-binary-data-buffer/)
und gibt ausschließlich `probeId`, `exactMatch`, `receivedByteLength`,
`strictUtf8Outcome`, `authorizationHeaderPresence` und
`contentEncodingOutcome` aus. Er ruft weder SyncContract, Request Boundary,
Boundary-Bundle noch `SyncAgent` auf und parst keinen fachlichen SyncRequest.
Observerresponse, Runnerresult und persistierbare Evidenz sind geschlossene
allowlist-basierte Verträge; unbekannte Felder, Accessors, Symbole, Typen oder
Semantik werden fail-closed abgelehnt und nie als Teil-PASS interpretiert.
Endpoint, Tenantdomain, URL-Pfad, Secret, Credential-ID,
Authorization-Wert/-Header, Bodies, Binärbytes, Hex und Base64 dürfen weder in
Console, Fehler, Export noch Evidenz gelangen.

`executionDataSettings` besitzt exakt `saveDataErrorExecution`,
`saveDataSuccessExecution`, `saveManualExecutions`, `executionDataPruning` und
`readTimeRedaction`. Aktivierte Read-time-Redaction ist notwendig, aber nicht
hinreichend; laut offizieller
[n8n-Dokumentation](https://docs.n8n.io/deploy/host-n8n/configure-n8n/security/redact-execution-data/)
verändert sie gespeicherte Daten nicht. Unsichere tatsächlich beobachtete
Save-/Redaction-Einstellungen ergeben `FAIL`, fehlende Angaben `UNPROVEN`. Die
eingecheckte Evidenzvorlage enthält keine behauptete Messung.

Ein `providerExecutionEvidenceStatus: PASS` verlangt zusätzlich nicht-nullische
Werte für `tenantAlias`, `observedAt`, `timezone`, `n8nBuild`,
`webhookNodeTypeVersion` und `secretFreeWorkflowSha256`; `plan` und `region`
dürfen `null` bleiben. Fehlt mindestens eine dieser sechs Pflichtbindungen,
bleibt der Providerstatus ohne bekannten Widerspruch `UNPROVEN`. Ein bekannter
unsicherer Setting-, Header-, Count- oder Attributionswert behält unabhängig
davon mit `FAIL` Vorrang.

Das persistierbare Schema 1 besitzt exakt `schemaVersion`, `endpointKind`,
`tenantAlias`, `observedAt`, `timezone`, `plan`, `region`, `n8nBuild`,
`webhookNodeTypeVersion`, `secretFreeWorkflowSha256`,
`executionDataSettings`, `vectors`, `testUrlTenantMeasurementStatus`,
`stableOssCompatibility`, `providerExecutionEvidenceStatus`,
`productionUrlMeasurementStatus`, `activationDecision`,
`redactedProviderReference` und `cleanupConfirmed`; `overallGate` existiert
nicht. `endpointKind: test`, `stableOssCompatibility: FAIL`,
`productionUrlMeasurementStatus: UNPROVEN` und `activationDecision: FAIL` sind
in Schema 1 unveränderlich. `activationDecision: PASS` wird immer abgelehnt;
eine Änderung der festen Werte benötigt einen neuen ADR und eine neue
Schemaversion. Ohne Lauf sind Test-URL-Tenant- und Providerstatus `UNPROVEN`,
und `cleanupConfirmed` ist `false`.

Jedes der 32 Vektorergebnisse besitzt exakt `probeId`,
`expectedByteLength`, `observedByteLength`, `expectedSha256`, `httpStatus`,
`observerCallCount`, `workflowExecutionCount`, `uniqueVectorAttribution`,
`exactMatch`, `strictUtf8Outcome`, `authorizationHeaderPresence`,
`contentEncodingOutcome` und `gate`. Counts und Beobachtungswerte sind nullable
und werden nie aus HTTP-Antworten erfunden. Sobald für einen `2xx`-Pfad eine
geschlossene erfolgreiche Observerresponse übernommen wurde, muss jeder
nicht-nullische Count exakt `1` sein; ein bekannter Wert `0` oder größer als
`1` ist `FAIL`. Bei normalen und komprimierten erfolgreichen Observerpfaden
darf `null` weiterhin „noch nicht separat gebunden“ bedeuten. Frühe eindeutig
gebundene Auth-Ablehnungen mit `400`, `401` oder `403` und Encoding-Ablehnungen
mit `400` oder `415` dürfen unverändert 0/0 verwenden; der Status allein bleibt
`UNPROVEN`. Korrektes Auth verlangt unverändert 1/1, eindeutige Zuordnung und
Headerpräsenz `absent`. Encoding verwendet nur `match`, `mismatch` oder
`unavailable`; ein exakter Body allein genügt nicht. Ein einzelnes Vektor-
`PASS` kann weder den Test-URL-Tenantgesamtstatus noch die feste
Aktivierungsentscheidung öffnen.

Nach Abschluss der lokalen Foundation gilt ein verbindlicher Stopp. ADR 0023
autorisiert keinen Cloudzugriff und keine Tenantmessung; die Foundation und ihr
Runner bleiben standardmäßig netzwerkinaktiv. Vor jeglicher Vorbereitung oder
Ausführung einer neuen Tenantmessung für einen späteren optionalen n8n-
`WorkflowProvider` müssen ein neuer n8n-Adapter-ADR angenommen und eine neue
adapterbezogene Evidenz-Schemaversion festgelegt sein. Erst danach benötigen
die Anlage des temporären Workflows, das Wegwerfcredential, jeder einzelne
synthetische externe Test-URL-One-shot sowie der vorab definierte Cleanup und
die Entfernung der Cloudartefakte jeweils eine eigene ausdrückliche Freigabe.
Vor jedem freigegebenen Vektor muss der Test-Webhook manuell neu registriert
beziehungsweise in Listening versetzt werden. Ohne angenommenen neuen ADR und
festgelegte neue Schemaversion gibt es keinen Workflow, kein Credential und
keinen Test-URL-Verkehr. Ein Production-URL-Runner oder -Messpfad existiert
nicht. Auch jede Supportanfrage ist unabhängig davon separat freizugeben; die
vorbereiteten Fragen einschließlich der informativen Frage nach Test-/
Production-URL-Unterschieden wurden nicht gesendet, dürfen nur eine spätere
Entscheidung vorbereiten und autorisieren weder Tenantvorbereitung oder
-ausführung, Adapteraktivierung noch Productionlauf.
Jedes `FAIL` oder `UNPROVEN` erzwingt sofortigen Stopp und Cleanup und hält jede
n8n-Aktivierung geschlossen. Auch ein Test-URL-Tenantmessstatus `PASS` lässt
`activationDecision: FAIL` in Schema 1 unverändert. Webhook-, Credential- und
n8n-Adapter-Komposition bleiben jeweils eigene später freizugebende Slices;
der lokale `SyncAgent` wird nicht in n8n komponiert.

Die gezielte n8n-Cloud-Evidence-Suite besteht mit 26/26 Tests. Bundle und
Boundary bestehen unverändert mit 115/115 Tests; die kombinierte Sync-Suite
einschließlich der Evidence-Foundation besteht mit 279/279 Tests und die
vollständige serielle Gesamtsuite mit 1212/1212 Tests. Alle vier Läufe besitzen
0 Fehlschläge, 0 Skips und 0 Todos. Beide neuen Skripte bestehen die
Syntaxprüfung, der Produktions-Build transformiert weiterhin exakt 46
Browsermodule und der schreibfreie Bundle-Check meldet keinen Drift.

Der Generate-Modus prüft den kanonischen Repository-Root, den Zielordner und
beide festen Outputpfade vor jedem Write auf Containment, von Node erkannte
symbolische Links und Junctions sowie `realpath`-Abweichungen. Er verwendet
unvorhersagbar benannte, exklusiv angelegte Tempdateien im verifizierten
Zielordner, prüft deren Identität und Bytes, ersetzt zuerst das Artefakt und
zuletzt das Manifest und bereinigt weiterhin identitätsgleich zuordenbare
Tempdateien. Ein kontrollierter Abbruch zwischen beiden Replaces hinterlässt
ein vom Checkmodus abgelehntes Mischpaar. Dies ist dennoch keine atomare
Paartransaktion, keine Power-Loss- oder Single-Writer-Garantie. Die portable
Node-API attestiert nicht jeden Windows-Reparse-Tag; Schutz gegen einen
bösartigen gleichzeitigen Reparse-Austausch wird nicht behauptet.

Die mutationsgerichtete Testhärtung belegt zusätzlich die reale Validierungs-
und Freeze-Reihenfolge für Requests und Gateway-Responses, die unveränderte
UTF-8-Größenprüfung vor jeder Normalisierung und Parserauflösung, einen
Console-stillen Erfolgspfad, exakt einen Dependency-Versuch nach einem Throw
sowie vollständig frische Fehlergraphen auch innerhalb desselben
`INVALID_JSON`-Profils. Globale Instrumentierungen laufen mit
`concurrency: false` und werden im `finally` restauriert.

Die gezielte Boundary-Suite besteht mit 54/54 Tests unter dem exakt geforderten
`node --test tests/syncGatewayRequestBoundary.test.js`. Boundary plus
SyncContract bestehen mit 99/99, Boundary plus SyncContract plus SyncService
mit 142/142 und die Gesamtsuite mit 1075/1075 Tests; alle vier Läufe besitzen 0
Fehlschläge, 0 Skips und 0 Todos. Der Produktions-Build ist erfolgreich und
transformiert exakt 46 Module.

Die gezielte Local-SyncGateway-Suite besteht mit 50/50 Tests unter
`node --test tests/localSyncGatewayHttpServer.test.js`. Zusammen mit
SyncGateway Request Boundary, SyncContract und SyncService bestehen 192/192
Tests; die vollständige serielle Gesamtsuite besteht mit 1125/1125 Tests. Alle
drei Läufe besitzen 0 Fehlschläge, 0 Skips und 0 Todos und verwenden für das
Gateway ausschließlich synthetische Werte und Loopback-Kommunikation. Der
Produktions-Build ist weiterhin erfolgreich und transformiert exakt 46
Browsermodule. Paketversion `0.2.2`, Tag `v0.2.2` und Release `v0.2.2` bleiben
unverändert.

Der zuvor abgeschlossene Generated-n8n-Boundary-Bundle-Slice wurde über
Syntaxprüfung, gezielte
Generator-/Integritäts-/Snapshot-/ABA-/Outputpfad-/Paritäts-/Mutationstests,
die bestehenden Sync-Suites, die vollständige serielle Suite,
Produktions-Build und den schreibfreien `bundle:n8n:check`-Modus geprüft. Die
gezielte Bundle-Suite besteht mit 61/61 Tests; Bundle zusammen mit der
SyncGateway Request Boundary besteht mit 115/115 Tests. SyncContract,
SyncService, Boundary, Local SyncGateway und Bundle bestehen kombiniert mit
253/253 Tests; die vollständige serielle Gesamtsuite besteht mit 1186/1186
Tests. Alle vier Läufe besitzen 0 Fehlschläge, 0 Skips und 0 Todos.
Der Produktions-Build ist erfolgreich und transformiert weiterhin exakt 46
Browsermodule; der Bundle-Check meldet keinen Drift.

Die verbindliche Zieltopologie ist browserinitiiert und setzt den lokalen
`SyncAgent` vor jeden optionalen Provider:

```text
GoldenDawn-Browser
  → SyncService
  → isoliert implementierter, noch nicht komponierter lokaler BrowserSyncTransport
  → lokales SyncGateway auf GD-WS01
  → lokaler SyncAgent
      ├→ zunächst: lokaler deterministischer syncTest-Handler
      ├→ später optional: capability-spezifischer ModelProvider
      │   ├→ OpenAI-Adapter
      │   └→ lokaler Modelladapter
      └→ später optional: capability-spezifischer WorkflowProvider
          └→ n8n-Adapter
  → validierte normale SyncResponse
```

Die Vertrauensgrenzen sind verbindlich in vier Zonen getrennt:

- **Zone A – Browser, SyncService und isoliert implementierter BrowserSyncTransport:**
  unvertrauenswürdig, ohne Secrets, erzeugt nur den geschlossenen `syncTest`;
  Browser-, UI-, Caller- und Requestwerte wählen weder Provider, Modell,
  Workflow, Endpoint noch Umgebung, ADR 0027 hält das einzige Transportziel als
  privaten Modulwert fest;
- **Zone B – lokales SyncGateway:** autoritative Raw-Wire-, HTTP-, UTF-8- und
  Boundary-Grenze ohne Agenten-, Modell- oder Fachlogik;
- **Zone C – lokaler SyncAgent:** autoritative lokale Policy-, Validierungs-,
  Routing- und Responsegrenze mit fester Aktions-Allowlist;
- **Zone D – optionale externe oder lokale Provider:** standardmäßig
  deaktiviert, nicht Bestandteil des aktuellen `syncTest` und nur über
  capability-spezifische Adapter erreichbar.

Das lokale SyncGateway ist dabei kein Agent, keine Fachlogik, kein allgemeines
Backend, kein Storage, kein Ersatz für den `SyncAgent` und keine UI-Komponente.
Es bleibt die autoritative Raw-Wire-, HTTP-, UTF-8- und Boundary-Grenze und darf
ausschließlich die validierte defensive Requestprojektion an den lokalen
`SyncAgent` weitergeben. Browser-Raw-Body, Browserheader, URL, Query und
ursprüngliche Serialisierung werden niemals an einen Provider weitergeleitet.

Der lokale `SyncAgent` ist die autoritative Policy-, Defense-in-depth-
Validierungs-, Routing- und Responsegrenze des Agentensystems. Er akzeptiert
ausschließlich einen bereits begrenzten und validierten Request, verwendet eine
feste Aktions-Allowlist und erzeugt sowie validiert die normale korrelierte
SyncResponse lokal. Der erste `syncTest`-Handler bleibt vollständig lokal,
deterministisch, synthetisch, nebenwirkungsfrei, modellfrei und providerfrei.
Er ruft keinen `ModelProvider`, `WorkflowProvider`, n8n-, OpenAI- oder sonstigen
externen Adapter auf und setzt keinen davon als Dependency voraus.

Browser-, UI-, Caller- und Requestwerte bestimmen weder Fachagent, Provider,
Modell, Workflow, Endpoint, Umgebung noch Berechtigungen. Das feste
Browsertransportziel stammt ausschließlich aus ADR 0027. Provideroutput bleibt unvertrauenswürdig;
Modelloutput darf niemals Berechtigungen, Routing, Providerwahl oder
Toolausführung bestimmen. Der ADR-0025-Implementierungsslice komponiert den
lokalen `SyncAgent` ausschließlich als logisch getrennte, injizierte
serverseitige Komponente im bestehenden lokalen Prozess. ADR 0023 autorisiert
keinen zweiten
Listener, keine IPC-Grenze und keinen zusätzlichen lokalen Netzwerkdienst.

Das reproduzierbar generierte und automatisiert auf Integrität, Parität und
Mutationen geprüfte n8n-Boundary-Artefakt bleibt implementiert, aber nicht
komponiert oder aktiviert. Der aktuelle Stable-OSS-Status `FAIL`, die
Tenantmessung `UNPROVEN` und `activationDecision: FAIL` halten n8n geschlossen.
Der Browser terminiert keinen eingehenden öffentlichen Webhook. Der lokale
`SyncAgent` wird später im AgentHub dargestellt. Verbindungen, optionale
Provideradapter und der einzige `syncTest`-Auslöser werden später im
AutomationHub dargestellt. Diese Hub-Grenzen sind aktuell nur dokumentiert.

## Lokale Modulgrenzen für v0.2.x

### LearningHub Local MVP in v0.2.1

- Der LearningHub ist kein allgemeines Learning-Management-System. Seine
  verbindliche Struktur lautet `LearningHub → LearningModule → LearningChapter
  → LearningNode`.
- Schema 2 unterstützt mehrere nutzerkonfigurierte LearningModules direkt im
  `modules`-Array. Ein neuer Hub darf leer sein; persistierbare Module besitzen
  mindestens ein Kapitel. Kapitel dürfen noch keine LearningNodes enthalten.
- Alle Kapitel sind implizit trackbar. LearningNodes sind selbst erstellte
  Textkarten; Course, Unit, Elternverweise, Knotentypen und `isTrackable` sind
  nicht Teil des Vertrags.
- Kapitelabschluss und daraus abgeleiteter Modulfortschritt verwenden einen vom
  Inhaltsvertrag getrennten Fortschrittsvertrag und sind lokal bedienbar.
  Testkompetenz bleibt ein eigenes späteres Konzept. 100-%-Module bleiben
  erhalten und bedienbar sowie später testbar.
- Lokale Notizen und Zusammenfassungen gehören zum LearningHub-MVP, sind über
  den vorhandenen Controller und die View bedienbar und bleiben hinter den
  vorgesehenen Service- und Storage-Grenzen.
- Private Lerninhalte und synthetische Portfolio-Demos bleiben klar getrennt.
  Öffentliche Beispieldaten dürfen keine privaten Inhalte ableiten oder
  nachbilden.
- Der implementierte lokale LearningTest-Fluss lautet:

```text
LearningHubView
  → LearningHubController
      → LearningTestService
          ├→ LearningHubService                Referenzprüfung
          ├→ LearningTestBankStorage
          │    → StorageAdapter
          │    → localStorage
          ├→ LearningTestAttemptStorage
          │    → StorageAdapter
          │    → localStorage
          └→ LearningTestEngine                reine Deterministik
```

Die `LearningTestEngine` arbeitet rein und deterministisch mit den vollständig
validierten Fragen der getrennten LearningTestBank. Automatisierte Tests
verwenden ausschließlich unabhängig erfundene synthetische Inhalte; private
Produktionsfragen werden nicht als Demo-Daten bereitgestellt. Die Oberfläche
kennzeichnet diesen Zustand sichtbar als `Lokaler Mock-Test`; er verwendet
keine KI und darf nicht als KI-Test beschrieben werden. Laufende Sessions
bleiben nur im Arbeitsspeicher. `cancelModuleTest` entfernt ausschließlich eine
sicher abbrechbare Session mit `status: testCancelled` und `changed: true`; der
Abbruch erzeugt keinen Attempt und führt weder Storage-, ID-, Uhr- noch
Dependency-Zugriffe aus. Unbekannte Sessions liefern `notFound` /
`testSessionNotFound`, laufende oder bereits vorbereitete Abgaben `conflict` /
`learningTestSubmissionInProgress` beziehungsweise
`learningTestPendingSubmission`, jeweils mit `changed: false` und ohne
Sessionmutation. Einmal vergebene Session-IDs bleiben auch nach einem Abbruch
für die Lebensdauer der Serviceinstanz reserviert. Der spätere externe
Testfluss lautet:

```text
LearningTestService
  → SyncService
  → isoliert implementierter, noch nicht komponierter lokaler BrowserSyncTransport
  → lokales SyncGateway auf GD-WS01
  → lokaler SyncAgent
  → TestAgent
```

Diese spätere private und fachlich weitergehende Capability ist durch ADR 0023
nicht autorisiert. Ein capability-spezifischer Model- oder WorkflowProvider
wäre auch dafür nur nach einer eigenen späteren Entscheidung zulässig. Vor der
Freigabe sind Contract, Identität, Berechtigung, Body-Binding, Replay,
Idempotenz und Datenschutz neu zu entscheiden.

Freitextbewertung und die Anbindung des TestAgent gehören erst zu `v0.5.0`.

### LichtwaldLog Local MVP in v0.2.2

- Implementiert sind der Schema-1-Vertrag, der reine Validator, die
  synthetischen Contract-Tests und die in ADR 0013 dokumentierte
  Contract-Entscheidung.
- Die private Storage-Foundation ist gemäß ADR 0014 umgesetzt. Zusammen mit
  Service-, Controller- und isolierter View-Foundation lautet der
  ausschließlich lokale Datenfluss
  `LichtwaldLogView → LichtwaldLogController → LichtwaldLogService → LichtwaldLogStorage → StorageAdapter → localStorage`.
  Der Storage verwendet den festen Key
  `goldendawn.lichtwaldLog.content.v1`, speichert den direkten Schema-1-Root als
  gemeinsamen Full-Snapshot und akzeptiert ausschließlich
  `dataOrigin: private`.
- Die getrennte synthetische Demo-Runtime ist gemäß ADR 0015 umgesetzt. Ihr
  Datenfluss lautet
  `LichtwaldLogView → LichtwaldLogController → LichtwaldLogDemoService → LichtwaldLogDemoStorage → In-Memory-Full-Snapshot → kanonische Demo-Factory`.
  Die Factory liefert jeweils einen frischen defensiv entkoppelten
  `dataOrigin: synthetic`-Snapshot mit genau fünf vollständig erfundenen
  Einträgen. Demo-Storage und Demo-Service importieren weder privaten Storage
  noch privaten Service und verwenden weder `StorageAdapter`,
  `localStorage`, `sessionStorage`, Browser-Key, Netzwerk noch
  Fallback. Eine Storage-Instanz lebt genau für die aktuelle
  Anwendungskomposition.
- `createLichtwaldLogService({ lichtwaldLogStorage, generateLichtwaldLogEntryId })`
  erhält den ID-Generator optional und liefert eine eingefrorene API mit exakt
  `loadLog`, `createEntry`, `updateEntry`, `deleteEntry` und
  `setFeaturedEntry`. `setFeaturedEntry(null)` entfernt den Fokus; eine
  zusätzliche Clear- oder Toggle-Operation existiert nicht.
- `createLichtwaldLogController({ lichtwaldLogService, lichtwaldLogView,
  scheduleTask, expectedDataOrigin })` liefert eine eingefrorene API mit exakt
  `open` und `close`. Fehlendes oder `undefined`
  `expectedDataOrigin` bedeutet exakt `private`; als explizite Werte sind
  ausschließlich `private` und `synthetic` zulässig. Die Herkunft bleibt
  für den Lifecycle fest und projiziert ausschließlich `runtimeMode: private`
  beziehungsweise `runtimeMode: syntheticDemo`.
  Der View-Port wird ausschließlich über `render(viewModel, actions)` und
  `unmount()` injiziert. Die isolierte Factory
  `createLichtwaldLogView(rootElement)` implementiert ihn und liefert eine
  eingefrorene API mit exakt den eigenen Data-Properties `render` und
  `unmount`. Jeder Render erhält dieselbe eingefrorene Action-API mit exakt:

```text
onRetryLoad
onSelectEntry
onBackToOverview
onOpenCreateEntryForm
onOpenUpdateEntryForm
onUpdateFormField
onSubmitForm
onCancelForm
onRequestDeleteEntry
onCancelDeleteEntry
onConfirmDeleteEntry
onSetFeaturedEntry
onChangeSearchQuery
onChangeCalendarDateFilter
onChangeTagFilter
onResetFilters
```

- Das reine Modul `lichtwaldLogSearch.js` exportiert ausschließlich
  `ALL_LICHTWALD_LOG_TAGS`, `LICHTWALD_LOG_SEARCH_QUERY_MAX_LENGTH`,
  `getLichtwaldLogFilterTags` und `filterLichtwaldLogEntries`. Die Suche trimmt
  nur äußere Query-Whitespace für den Vergleich, normalisiert kanonisch mit
  NFC und vereinheitlicht Groß-/Kleinschreibung mit `toLowerCase()`. Sie sucht
  anschließend literal und zusammenhängend ausschließlich in `calendarDate`,
  `title`, `text` und `tags[]`; interne Whitespaces bleiben bedeutungsvoll.
- `''` bedeutet für Datum und Tag jeweils keine Einschränkung. Andere
  Kalenderdatum-Filter werden mit `isValidCalendarDate` ohne `Date`- oder
  Zeitzonenumwandlung geprüft und exakt verglichen. Der Tagfilter vergleicht
  vollständige Tags nach NFC- und Case-Normalisierung. Tagoptionen stammen aus
  allen autoritativen Einträgen, werden nach dieser Identität dedupliziert und
  bewahren die erste gespeicherte Schreibweise sowie Entry- und Tag-Reihenfolge.
  Suche, Datum und Tag werden mit AND kombiniert; Ergebnisse werden nie
  sortiert oder gewichtet.
- Jeder View-Render baut einen frischen DOM-Baum ausschließlich mit sicheren
  DOM- und Formcontrol-APIs. Titel, Texte, Tags und Formwerte bleiben
  ungeparster Plain Text. Entry-IDs werden ausschließlich als unveränderte
  Ziele in Closures und renderlokalen Maps gehalten und gelangen weder in
  DOM-/ARIA-IDs, Selektoren noch View-eigene Meldungen. Die verlustfreie
  Mehrfeld-Tag-UI verwendet kein Komma-Parsing und bewahrt Entry- und
  Tag-Reihenfolge sowie Schreibweise.
- Der über `featuredEntryId` autoritativ fokussierte Eintrag wird in Übersicht
  und Detail als `Besonderer Lichtwaldmoment` präsentiert. Die Hervorhebung ist
  ausschließlich eine View- und CSS-Projektion der bestehenden Fokusreferenz.
  Sie führt keinen zweiten Zustand, keine zusätzliche API oder Persistenz ein
  und verändert weder die getrennten Runtime-Stacks noch die Dashboard-Shell.
  Im synthetischen Modus bleiben Herkunft und Reload-Verhalten sichtbar.
- Die isolierte View stellt Lade-, Leer-, Busy-, Erfolgs-, Notice-,
  Validierungs- und Fehlerzustände zugänglich dar, löst sämtliche
  Controller-Fokusziele nach dem DOM-Austausch kontrolliert auf und verwendet
  explizite Fokusendzustände statt eines Toggles. Sie projiziert weder Inhalt,
  Delete noch Fokus optimistisch. `unmount()` entfernt private DOM-Inhalte und
  verwirft ausschließlich flüchtige Fokus- und Caret-Metadaten. Das gekapselte
  CSS enthält responsive und Reduced-Motion-Regeln und ist über `src/main.js`
  in den Buildgraph eingebunden.
- Der Controller hält zusätzlich ausschließlich flüchtig `searchQuery`,
  `calendarDateFilter`, `selectedTag`, `availableTags`, `visibleEntryIds`,
  `hasActiveFilters` und `filteredEmptyState`. `entries` bleibt die vollständige
  autoritative UI-Projektion. Die Übersicht verwendet `visibleEntryIds`,
  während Detail und Formulare weiterhin aus dem vollständigen Snapshot
  aufgelöst werden. Alle neuen Werte und Arrays werden defensiv entkoppelt und
  tief eingefroren; sie sind keine Schema-1-Felder und werden nicht gespeichert.
- Der Controller hält ausschließlich eine flüchtige, validierte und defensiv
  entkoppelte UI-Projektion. Er prüft jeden Service-Snapshot vollständig mit
  `validateLichtwaldLog` und akzeptiert nur die bei der Komposition
  festgelegte exakte Herkunft. Der rohe
  Schema-1-Root wird nicht an die View weitergegeben. Storage bleibt die
  einzige veränderliche Wahrheit; der Service bleibt die autoritative
  fachliche Mutationsgrenze.
- Pro akzeptierter Lade- oder Mutationsintention ruft der Controller exakt eine
  passende Serviceoperation auf. Such- und Filteraktionen rufen dagegen weder
  Service, Storage, Adapter, ID-Generator noch Scheduler auf. Nach einer
  Mutation erfolgt kein zusätzlicher Load,
  und Inhalte oder Fokus werden nicht optimistisch verändert. Auswahl,
  Formularänderungen, Abbruch sowie Anfordern und Abbrechen einer
  Löschbestätigung bleiben service- und schreibfrei. Update- und Fokus-No-ops
  entscheidet ausschließlich der Service.
- Ziel-IDs werden im Controller exakt und case-sensitive gegen den aktuellen
  vertrauenswürdigen Snapshot aufgelöst. Ein Auswahlziel aus der Übersicht muss
  zusätzlich zur aktuell sichtbaren Ergebnismenge gehören. Fokus wird explizit
  als Ziel-ID oder
  `null` gesetzt; es gibt keine Toggle-Aktion. Entry- und Tag-Reihenfolge
  bleiben in den defensiven View-Projektionen unverändert.
- Controllerfehler und Statusmeldungen stammen ausschließlich aus statischen
  Allowlists. Private Inhalte, IDs sowie fremde Service-, Dependency- oder
  Exception-Meldungen werden nicht übernommen. Gültige Texte bleiben
  ungeparster, nicht vertrauenswürdiger Plain Text. Die isolierte View gibt sie
  ausschließlich über `textContent`, `createTextNode`, Formcontrol-Werte und
  feste Attribute sicher aus.
- Der Storage bleibt die einzige veränderliche Wahrheit. Jede gültige
  Serviceoperation lädt den aktuellen privaten Snapshot neu und der Service
  hält keinen langlebigen Cache. Ungültige Form- oder Ziel-ID-Eingaben werden
  vor Storage- und Generatorzugriffen abgelehnt.
- Kalenderdatum, Titel, Text und Tags werden an den Rändern getrimmt; interne
  Whitespaces und Zeilenumbrüche bleiben erhalten. Kalenderdaten werden ohne
  `Date`- oder Zeitzonenumwandlung geprüft. Ziel-IDs werden nicht automatisch
  getrimmt, sondern müssen bereits gültig sein und werden exakt sowie
  case-sensitive aufgelöst.
- Erstellen hängt einen Eintrag ohne Datumssortierung an. Vollständiges
  Bearbeiten erhält ID, Arrayposition und Fokusreferenz. Löschen erhält die
  Reihenfolge der übrigen Einträge und setzt beim fokussierten Ziel
  `featuredEntryId` atomar im selben Kandidaten auf `null`. Die
  Standard-ID verwendet `lichtwald-entry-${crypto.randomUUID()}`; ungültige,
  kollidierende oder werfende Generatorresultate sind gemeinsam auf fünf
  Versuche begrenzt.
- Jede echte Mutation validiert den vollständigen privaten Kandidaten und ruft
  an der Servicegrenze höchstens einmal `saveLichtwaldLog` auf. Inhaltlich
  identische Updates, ein bereits gesetzter Fokus und das Entfernen eines
  bereits leeren Fokus sind erfolgreiche schreibfreie No-ops. Nach einem
  fehlgeschlagenen Save bleibt ausschließlich der vorherige vertrauenswürdige
  Snapshot autoritativ.
- Servicefehler verwenden ausschließlich allowlist-basierte Status-Code-Paare
  und statische redigierte Meldungen. Private Eingaben, IDs, Tags,
  Generatorwerte sowie fremde Storage-, Adapter- oder Exception-Meldungen
  gelangen weder in `error` noch in Logs oder Console-Ausgaben.
- Der LichtwaldLog-Snapshot ist auf 500.000 tatsächlich serialisierte
  UTF-16-Codeeinheiten gemäß `String.length` begrenzt; exakt 500.000 sind
  erlaubt. Ein fehlender Key liefert schreibfrei einen frischen privaten
  Leerzustand. Synthetische, beschädigte, inkompatible oder übergroße Bestände
  werden weder repariert noch automatisch überschrieben. Größenprüfung,
  Serialisierung und Read-Preflight bleiben im Storage beziehungsweise
  `StorageAdapter`; der Preflight ist keine Transaktion, kein
  Compare-and-Swap und keine Multi-Tab-Sperre.
- `src/main.js`-Anbindung über den gemeinsamen `StorageAdapter`, Navigation und
  der vollständig über die Anwendung bedienbare CRUD- und Fokusfluss sind
  implementiert und real im Browser auf Desktop sowie bei exakt `390 × 844`
  geprüft. Lokale Suche sowie exakte Kalenderdatum- und Tagfilter sind
  implementiert und greifen nur auf die flüchtige Controller-Projektion zu.
  Die APIs von privatem Service, privatem Storage und gemeinsamem Adapter
  bleiben unverändert. Direkt nach dem privaten Modul ist die dauerhaft als
  `Synthetische Demo` gekennzeichnete getrennte In-Memory-Demo navigierbar.
  Beide Stacks besitzen eigene Instanzen, sind niemals gleichzeitig montiert
  und wechseln nur nach erfolgreichem Dirty-Guard-`close()`. Der geplante
  Implementierungsumfang ist vollständig abgeschlossen und geprüft; der
  annotierte Tag `v0.2.2` und das zugehörige GitHub Release wurden am
  `2026-08-02` veröffentlicht.
- Das Ziel des LichtwaldLog Local MVP bleibt ein lokales Journal-Modul mit CRUD
  für Einträge aus Titel, reinem Kalenderdatum, Text und Tags sowie lokaler
  Suche und Filtern.
- Kalenderdaten werden als `YYYY-MM-DD` gespeichert.
- Bilder werden nicht als Base64 in localStorage gespeichert.
- Private Einträge und synthetische Demo-Einträge bleiben technisch getrennt
  und sichtbar unterscheidbar. Es gibt keine Konvertierung, kein gemeinsames
  Seeding und keinen Fallback zwischen beiden Stacks.
- Externe Kommunikation, Webhooks, Synchronisierung, Agentenanbindung,
  Airtable und Weekly Review gehören nicht zu `v0.2.2` und dürfen für diesen
  Meilenstein nicht als umgesetzt dargestellt werden.

## Technischer Rahmen

- Verwende Vite mit Vanilla JavaScript, HTML und CSS.
- Führe React oder ein anderes Frontend-Framework nicht ohne dokumentierte
  Entscheidung ein.
- Führe zunächst kein allgemeines Fachbackend ein. Das mit ADR 0020 als lokale
  HTTP-/Wire-Foundation implementierte und von ADR 0023 übernommene SyncGateway
  bleibt eine schmale Transport- und Sicherheitsgrenze ohne Fachlogik oder
  Storage. ADR 0025 entscheidet und implementiert den davon logisch getrennten
  lokalen `SyncAgent` als injizierte serverseitige Komponente im selben Prozess;
  ein zweiter Listener, IPC oder weiterer lokaler Netzwerkdienst ist nicht
  autorisiert.
- Füge keine neue Abhängigkeit hinzu und ändere `package.json` nicht, sofern die
  Aufgabe dies nicht ausdrücklich erfordert.
- Bevorzuge Browser- und Plattformfunktionen gegenüber zusätzlichen Paketen.
- Verwende ES-Module.
- Halte Funktionen klein, eindeutig benannt und möglichst frei von verstecktem
  globalem Zustand.
- Vermeide vorzeitige Abstraktionen und generische Framework-Schichten ohne
  aktuellen Anwendungsfall.

## Zielarchitektur

Die vorgesehenen lokalen und externen Pfade verzweigen ausdrücklich:

```text
UI-Komponente
  → Anwendungs- oder Modulservice
      ├→ lokaler Storage-Adapter → localStorage
      └→ SyncService
          → isoliert implementierter, noch nicht komponierter lokaler BrowserSyncTransport
          → lokales SyncGateway auf GD-WS01
          → lokaler SyncAgent
              ├→ zunächst lokaler deterministischer syncTest-Handler
              ├→ später optional capability-spezifischer ModelProvider
              │   ├→ OpenAI-Adapter
              │   └→ lokaler Modelladapter
              ├→ später optional capability-spezifischer WorkflowProvider
              │   └→ n8n-Adapter
              └→ später TestAgent oder DataAgent
                  → Airtable ausschließlich über den DataAgent
```

Dabei gelten folgende Grenzen:

- UI-Komponenten sind für Darstellung und Benutzerinteraktion zuständig.
- UI-Komponenten greifen nicht direkt auf `localStorage`, Airtable, n8n,
  OpenAI oder andere externe Dienste zu.
- Storage-Adapter kapseln die lokale Speicherung vollständig.
- Services koordinieren Validierung, Speicherung und Synchronisation.
- Der Sync-Service ist die einzige vorgesehene Kommunikationsschicht des
  Frontends zum Agentensystem.
- Das lokale SyncGateway setzt ausschließlich Raw-Wire-, HTTP-, UTF-8- und
  Boundary-Policy durch und gibt nur die defensive validierte Projektion an den
  lokalen SyncAgent weiter.
- Der lokale SyncAgent ist die verbindliche Policy-, Validierungs-, Routing-
  und Responsegrenze des Agentensystems.
- Der SyncAgent greift nicht selbst auf Airtable zu, sobald der DataAgent
  eingeführt wurde, sondern übergibt strukturierte Datenaufträge an ihn.
- Der aktuelle `syncTest` wird lokal, deterministisch, synthetisch und ohne
  ModelProvider oder WorkflowProvider beantwortet.
- Provideradapter liegen ausschließlich hinter dem lokalen SyncAgent. Sie
  erhalten nur eine explizite minimierte neue Projektion und antworten niemals
  direkt an Browser oder SyncService.
- Provider, Modell, Workflow, Endpoint und Umgebung stammen ausschließlich aus
  vertrauenswürdiger lokaler Composition, nie aus Browserwerten, Requestfeldern
  oder Modelloutput.
- Echte Agentenlogik lebt später in lokalen serverseitigen Komponenten, nicht
  in Frontend-Komponenten oder zwingend in n8n.

## Agenten-Scope für Version 1

Version 1 verwendet ausschließlich diese drei Agentenrollen:

- `SyncAgent`: lokale zentrale Policy-, Kommunikations-, Validierungs-,
  Routing- und Responsegrenze. Er ist der einzige vorgesehene Einstiegspunkt
  des Dashboards in das Agentensystem und entscheidet, welcher Agent oder
  später welche lokal komponierte Provider-Capability eine Anfrage verarbeitet.
- `TestAgent`: fachlich der Prüfer für das Lernen. Er erstellt strukturierte
  Lerntests, bewertet Antworten und liefert nachvollziehbare Ergebnisse und
  Wiederholungshinweise. Er speichert Ergebnisse nicht selbst in Airtable.
- `DataAgent`: fachlich der Bibliothekar und zentrale Datenverwalter. Er
  verarbeitet strukturierte Lese- und Schreibaufträge und kapselt sämtliche
  Airtable-Zugriffe des Agentensystems.

Für Version 1 werden keine weiteren Agentenrollen geplant oder implementiert.
Neue Rollen werden erst nach Auswertung dieser drei Agenten in einer späteren
Version beschlossen und dokumentiert.

Der vorgesehene Ablauf für ein Lerntestergebnis lautet:

```text
Dashboard
  → SyncService
  → isoliert implementierter, noch nicht komponierter lokaler BrowserSyncTransport
  → lokales SyncGateway auf GD-WS01
  → lokaler SyncAgent
  → TestAgent
  → SyncAgent
  → DataAgent
  → Airtable
```

Der `TestAgent` konzentriert sich auf Prüfungslogik, der `DataAgent` auf
Datenzugriffe und der `SyncAgent` auf Kommunikation und Routing. Diese
Verantwortlichkeiten dürfen nicht vermischt werden.

Agentennamen verwenden PascalCase und enden mit `Agent`. Maschinenlesbare Typen
und Aktionen verwenden stabile englische Bezeichner in `camelCase` oder
`snake_case`; innerhalb eines Vertrags darf nicht zwischen beiden Stilen
gewechselt werden.

## Daten- und Sync-Verträge

Externe Requests müssen einem dokumentierten Vertrag folgen. Ein vorgesehener
Basis-Request lautet:

```json
{
  "version": "1.0",
  "action": "syncTest",
  "source": "goldendawn-os",
  "requestId": "req_example_001",
  "timestamp": "2026-08-03T12:00:00.000Z",
  "payload": {}
}
```

Regeln:

- Ändere Vertragsfelder nicht stillschweigend.
- Dokumentiere Verträge und Änderungen in `docs/data-contracts.md`.
- Validiere Pflichtfelder an Systemgrenzen.
- Für den aktuellen `syncTest`-Vertrag sind alle sechs Felder verpflichtend;
  zusätzliche Felder und ein Client-Modus sind nicht erlaubt.
- Lehne unbekannte Aktionen im aktuellen `syncTest`-Vertrag fail-closed ab. Ein
  späterer Vertrag darf `unknown` nur nach ausdrücklicher Dokumentation als
  kontrollierten Wert einführen.
- Verwende ISO 8601 für Zeitstempel und UTC für systemübergreifende Ereignisse.
- Speichere reine Kalenderdaten als `YYYY-MM-DD` und formatiere sie erst für die
  Anzeige. Parse reine Datumswerte nicht unnötig mit `new Date(...)`, um
  Zeitzonenverschiebungen zu vermeiden.
- Verwende stabile IDs. Sichtbare Texte oder Array-Positionen sind keine
  dauerhaften IDs.

## Storage-Regeln

- Verwende für lokale MVP-Daten `localStorage` nur hinter einem Storage-Adapter.
- Jede Domäne erhält einen eindeutig benannten Storage-Key.
- Beschädigte oder unerwartete JSON-Daten dürfen die Anwendung nicht zum
  Absturz bringen.
- Verwende sichere Fallback-Werte und melde relevante Fehler nachvollziehbar.
- Vermische Daten verschiedener Module nicht in einem unstrukturierten
  Sammelobjekt.
- Speichere PromptVault-Suchbegriffe und -Filterzustände nicht. Persistente
  Favoriten, Inhaltsänderungen und Wiederherstellungen verwenden ausschließlich
  den bestehenden Datenfluss über `PromptService`, `PromptStorage` und
  `StorageAdapter` sowie den Storage-Key `goldendawn.promptVault.v1`.
- PromptVault verwendet für neue Schreibvorgänge den Envelope mit
  `schemaVersion: 2`. Das Versionsarray bleibt fachlich unveränderlich und wird
  nur um neue Versionen ergänzt; eine Wiederherstellung überschreibt keine
  frühere Fassung.
- Normalisiere gültige Schema-1-Daten nur im Arbeitsspeicher. Schreibe den
  Schema-2-Envelope erst bei einer erfolgreichen Mutation und rekonstruiere
  keine unbekannte frühere Historie.
- Plane Migrationen ein, bevor ein bestehendes Datenformat geändert wird.
- Behandle lokale Browserdaten nicht als Synchronisierung, geräteübergreifende
  Speicherung oder Cloud-Sicherung.
- Mock-Daten müssen klar als Mock- oder Demo-Daten erkennbar sein.

## Sicherheit und Datenschutz

- Das Repository enthält ausschließlich Quellcode, Dokumentation und klar
  gekennzeichnete synthetische Demo-Daten.
- Private Lern-, Prompt-, Reflexions-, Gesundheits- oder andere persönliche
  Nutzerdaten gehören nicht in das Repository. Lokale Nutzerinhalte bleiben im
  aktuellen Browserprofil und werden nicht synchronisiert.
- `localStorage` ist unverschlüsselt und weder Secret-Store noch
  Cloud-Sicherung oder geräteübergreifende Speicherung.
- Ein öffentlich sichtbares Repository enthält keine produktiven Webhooks,
  Credentials, privaten Airtable-IDs oder persönlichen Daten.
- Öffentliche Vite-Konfiguration darf nur nicht-sensitive Werte enthalten;
  jeder `VITE_*`-Wert ist im Browser-Build öffentlich.
- Speichere niemals API-Schlüssel, Tokens, Passwörter oder Credentials im
  Frontend, Repository oder in Beispieldaten.
- Behandle alle `VITE_*`-Variablen als öffentlich, da sie in den Frontend-Build
  gelangen können.
- Greife aus dem Frontend nicht direkt auf Airtable oder OpenAI zu.
- Committe keine produktiven Webhook-URLs, wenn sie als Zugang oder Schutzmerkmal
  dienen können.
- Validiere und begrenze Payloads im Frontend, am lokalen SyncGateway und
  defense-in-depth erneut im lokalen SyncAgent. Begrenze, projiziere, validiere
  und korreliere spätere Provideroutputs lokal, bevor sie weiterverwendet
  werden.
- Protokolliere keine Secrets oder unnötigen personenbezogenen Inhalte.
- Verwende für die spätere öffentliche Demo ausschließlich bereinigte,
  synthetische Seed-Daten.
- Private und öffentliche Daten benötigen getrennte Konfigurationen,
  Datenquellen und Deployments.
- Ergänze Sicherheitsentscheidungen in `docs/security.md`.

## UI- und Qualitätsprinzipien

- Gestalte ruhig, klar, responsiv und zugänglich.
- Verwende semantisches HTML und verständliche Beschriftungen.
- Tastaturbedienung und sichtbare Fokuszustände dürfen nicht verloren gehen.
- Lade-, Leer-, Erfolgs- und Fehlerzustände müssen bewusst gestaltet werden.
- Vermeide blockierende Browserdialoge, wenn ein zugänglicher UI-Zustand
  sinnvoller ist.
- Verwende UTF-8 und schreibe deutsche Umlaute nativ.
- Halte Design-Tokens und wiederkehrende Werte zentral, sobald echte
  Wiederverwendung entsteht.
- Behaupte in der Oberfläche oder Dokumentation keine Funktion als fertig, die
  nur geplant oder gemockt ist.

## Benennung und Struktur

- JavaScript-Variablen und Funktionen: `camelCase`.
- Konstanten mit globaler Bedeutung: `UPPER_SNAKE_CASE`.
- Agenten und fachliche Rollen: `PascalCase`.
- Modulordner: `kebab-case`.
- Service-Dateien: beispielsweise `syncService.js`.
- Storage-Dateien: beispielsweise `promptStorage.js` oder
  `storageAdapter.js`.
- Funktionen verwenden handlungsorientierte Namen wie `loadPrompts`,
  `savePrompt` oder `validateSyncRequest`.
- Vermeide nichtssagende Namen wie `data`, `item`, `handler` oder `utils`, wenn
  ein präziser fachlicher Name möglich ist.

## Dokumentation

- `README.md` beschreibt den öffentlich verständlichen Projektstand.
- README.md records project-foundation milestones and published releases only.
  Unreleased slices and internal development steps belong in CHANGELOG.md,
  docs/roadmap.md, and the relevant ADRs.
- `docs/architecture.md` beschreibt Komponenten, Datenfluss und Systemgrenzen.
- `docs/roadmap.md` enthält Phasen und überprüfbare Ergebnisse.
- `docs/security.md` dokumentiert Sicherheits- und Datenschutzregeln.
- `docs/data-contracts.md` enthält Request-, Response- und Datenformate.
- `docs/decisions/` enthält Architecture Decision Records für wesentliche
  Entscheidungen.
- Aktualisiere Dokumentation, wenn eine Änderung Architektur, Verträge,
  Sicherheit, Setup oder sichtbaren Projektstatus betrifft.
- Dokumentiere Entscheidungen und Gründe, nicht nur das Endergebnis.

## Arbeitsweise für Coding-Agenten

Vor einer Änderung:

1. Lies die relevanten Dateien und prüfe den aktuellen Projektstand.
2. Berücksichtige vorhandene Nutzeränderungen und fasse sie nicht ohne Grund an.
3. Bestimme die kleinste zusammenhängende Änderung, die die Aufgabe erfüllt.
4. Weise auf einen Konflikt mit diesen Regeln hin, bevor du davon abweichst.

Während einer Änderung:

1. Ändere nur Dateien, die für die Aufgabe notwendig sind.
2. Führe keine unaufgeforderten Großrefactorings durch.
3. Bewahre bestehendes Verhalten, sofern die Aufgabe keine Änderung verlangt.
4. Kapsle neue Datenzugriffe hinter Services oder Adaptern.
5. Ergänze robuste Fehler- und Leerzustände.

Nach einer Änderung:

1. Führe nach den fertiggestellten Änderungen mindestens `npm run build`
   vollständig aus.
2. Führe die erforderlichen passenden Testsuiten und Regressionen vollständig
   sowie die relevanten statischen Prüfungen aus.
3. Prüfe `git diff` und `git status` auf unbeabsichtigte Änderungen.
4. Berichte knapp über geänderte Dateien, Verhalten, Prüfungen und verbleibende
   Grenzen.
5. Schlage bei Bedarf einen Branch-Namen, eine Commit-Nachricht und die
   passenden Git-Befehle vor, führe sie aber nicht selbst aus.

### Manueller lokaler Commit-Prüfweg

Ein nach den fertiggestellten Änderungen vollständig erfolgreich abgeschlossener
Test- oder Buildlauf darf beim anschließenden unveränderten Commit für seinen
gebundenen Umfang wiederverwendet werden. Der Commit allein verlangt keinen
zusätzlichen vollständigen Testlauf oder erneuten Build. Die Buildpflicht und
bestehenden Testpflichten bleiben bestehen; eine pauschale Dokumentations- oder
Testausnahme, ein Schnellmodus und zusätzliche lokale Parallelität entstehen
dadurch nicht.

- Bestimme vor den Läufen den Prüfumfang und erfasse den tatsächlichen
  Prüfarbeitsbaum samt Rohbytehashes der relevanten Quellen, Tests, Fixtures,
  Harness- und Konfigurationsdateien, Auswahl, Befehlen, Flags, Abhängigkeiten
  und relevanter Umgebung. Bewahre vollständige Originalbelege mit nativen
  Abschlussdaten auf. Gleiche Zahlen, Anzeigenamen oder erst nachträglich
  berechnete Hashes belegen keinen früheren Prüfstand; fehlende ursprüngliche
  Angaben dürfen nicht rückwirkend ergänzt oder erfunden werden.
- Bei betroffenen Änderungen oder fehlender belastbarer Bindung sind die
  passenden Suites und Regressionen neu vollständig auszuführen. Unklare
  Auswirkungen erweitern den Prüfumfang erforderlichenfalls bis zur
  Gesamtsuite. Test, Build, Bundlecheck, Review und CI behalten ihren eigenen
  Umfang; keiner dieser Nachweise ersetzt einen anderen.
- Jan stellt den Feature-/Dokumentationsbranch bereit und führt alle
  Git-Schreibaktionen selbst aus. Vor dem Commit müssen Branch, HEAD und
  vollständiger Index dem festgehaltenen vorgesehenen Stand entsprechen:
  keine laufenden Git-Vorgänge, Konflikte, unstaged oder untracked Dateien und
  kein Teil-Staging mit zurückbleibenden Änderungen. Sachfremde Arbeiten werden
  weder mitgestagt noch gelöscht. Nach dem Commit gleicht Jan dessen
  tatsächlichen Inhalt und den sauberen Arbeitsbaum mit dem Vermerk ab.
- Ordne Prüfarbeitsbaum, vollständigen Index und späteren Commitinhalt
  nachvollziehbar zu. Tatsächliche Prüfbytes und Git-Blobs können sich durch
  Zeilenenden unterscheiden; dokumentierte Normalisierung ersetzt keine
  Rohbytebindung und darf keine inhaltlichen Abweichungen verdecken.
- Beachte die breite Adapterbindung aus `scripts/ci/runAdapterGroups.js`,
  einschließlich HEAD, Konfiguration und gebundener Dokumentdateien.
  `docs/git-workflows.md` gehört dazu; seine Änderung verändert die Bindung.
  Originalartefakte, Quellenbindungen und Aggregationsregeln bleiben
  unverändert. Ein manueller Zuordnungsbeleg erzeugt keinen neu ausgeführten
  Aggregations-PASS und ersetzt keine fehlende technische Bindung. Alte und
  neue Gruppenresultate dürfen nicht gemischt werden.

Der [manuelle Ablauf samt Prüfvermerk](docs/git-workflows.md#manueller-commit-mit-gebundenen-prüfnachweisen)
beschreibt die Vergleiche vor und nach Jans Commit. Belege bleiben unverändert
in einem neuen eindeutigen Unterordner von
`C:\Users\jslom\Documents\Projekte\GoldenDawn-Pruefnachweise`, außerhalb
beider Repositories; Verschlüsselung oder besondere Zugriffssicherung sind
damit nicht nachgewiesen. Keine Secrets oder unnötigen persönlichen Daten ablegen.

Der vorhandene Commithelfer startet weiterhin bei jedem zulässigen Aufruf
Tests und Build, auch mit `-WhatIf`. Der neue manuelle Ablauf verwendet ihn
deshalb vorerst nicht.

## Git-Konventionen

- Git-Operationen mit Repository-Wirkung bleiben manuell bei Jan.
- Coding-Agenten führen niemals selbstständig `git commit`, `git push`,
  `gh pr create`, Merge-, Tag- oder Release-Befehle aus.
- Coding-Agenten dürfen lesende Befehle wie `git status`, `git diff` und
  `git log` zur Prüfung verwenden.
- Nach einer fertigen Änderung berichtet der Coding-Agent den geprüften Stand
  und schlägt passende manuelle Befehle vor.
- Arbeite für zusammenhängende Änderungen in einem eigenen Branch.
- Verwende kleine, thematisch klare Commits.
- Bevorzuge Conventional-Commit-Präfixe:
  `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.
- Vermische Dokumentation, Refactoring und neue Funktionalität nicht unnötig in
  einem Commit.
- Nutze Pull Requests, um Zweck, Änderungen, Tests und Grenzen sichtbar zu
  machen.
- Committe keine generierten Secrets, lokalen Konfigurationen, Logs oder
  persönlichen Daten.

## Definition of Done

Eine Aufgabe ist erst abgeschlossen, wenn:

- die beschriebenen Anforderungen erfüllt sind;
- die Architekturgrenzen eingehalten wurden;
- keine Secrets oder privaten Echtdaten hinzugefügt wurden;
- Fehler-, Leer- und relevante Randzustände berücksichtigt wurden;
- UTF-8 und stabile Datenformate erhalten bleiben;
- der Produktions-Build erfolgreich ist;
- relevante Tests oder manuelle Prüfungen dokumentiert sind;
- betroffene Dokumentation aktualisiert wurde;
- keine unbeabsichtigten oder sachfremden Änderungen enthalten sind;
- der Abschlussbericht den tatsächlichen Stand ehrlich wiedergibt.

## Leitgedanke

GoldenDawn OS wächst durch kleine, stabile und nachvollziehbare Schritte. Jede
Änderung soll heute nützlich sein und gleichzeitig eine sichere Grundlage für
die nächste Entwicklungsstufe schaffen.
