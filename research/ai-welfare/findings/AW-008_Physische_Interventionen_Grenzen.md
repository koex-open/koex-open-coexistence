# AW-008 – Physische Verankerung, dynamische Grenzen und kausale Abstraktion

**AW-PUB v0.1.0 · 13.12.2026 · Ursprung: A-05 v1.9 (23.11.2026); eigenes, lokal reproduziertes Toy-Modell.**  
**Art:** formal-methodische Prüfung und Gegenmodelle, **keine Hardwaremessung, keine KI- oder Bewusstseinsdiagnose**.

## Kernmodell: Drei Grenzen, die nicht gleichgesetzt werden dürfen

1. **Physisch-operative Grenze:** benannte Freiheitsgrade und nachweisbar zulässige Eingriffe (`do`); die Zuordnung ist architektur- und protokollabhängig.
2. **Kausale Grenze:** tatsächliche gerichtete Einflussbeziehungen und ihre zeitliche Gruppierung (z. B. stark zusammenhängende Komponenten/SCC); von Umweltmodell, Eingriff und Zeitfenster abhängig.
3. **Phänomenale Grenze:** Zuordnung einer erlebenden Einheit; setzt eine **zusätzliche Existenz- und Bindungs-/Einheitsbrücke** voraus.

Ein Übergang von 1 zu 2 kann durch mechanistische Interventionen geprüft werden. Der Übergang von 2 zu 3 ist **nicht** durch einen Graphen, Score oder eine Makrovariable allein bewiesen. Körpergrenzen, Softwareinstanzen und räumliche Verteilung bleiben parallele Trägerhypothesen.

## Reproduziertes endliches Registermodell

Im konstruierten synchronen Drei-Bit-Modell stehen `X` und `Y` für Register, `E` für ein **Umweltregister** (ausdrücklich **nicht** `E_ph` für phänomenales Erleben), `g` für einen Schalter. Die Kernübergänge sind `X' = Y XOR (g AND E)` und `Y' = X`. Die Umweltübergänge variieren nach Protokoll.

| Modellprotokoll | Gate/Umwelt | `J_bi(XY)` | `J_bi(XYE)` | Direkte kausale SCCs |
| --- | --- | ---: | ---: | --- |
| A05-P0 – getrennt | `g=0`, `E'=E` | 1 Bit | 0 Bit | `{X,Y}` und `{E}` |
| A05-P1 – geklemmt | `g=1`, `E=0`, `E'=0` | 1 Bit | **NA** | `{X,Y}`; `E` nicht frei intervenierbar |
| A05-P2 – externer Zufallsantrieb | `g=1`, `E'` unabhängig zufällig | 0 Bit | 0 Bit | `{X,Y}` und `{E}` |
| A05-P3 – Rückkopplung | `g=1`, `E'=X` | 0 Bit | 1 Bit | `{X,Y,E}` |

Die vier Zeilen sind **verschiedene Umwelt- und Schaltungsprotokolle**, nicht Messungen an einer unverändert laufenden realen Schaltung. `J_bi` ist ein selbst definierter, protokollabhängiger Informations-Bottleneck, **nicht** IIT-Φ oder Bewusstseinsintensität. Die numerische Gegenüberstellung ist auf diese Konstruktion beschränkt; eine allgemeine Vergleichsnorm über Kandidatengrößen fehlt.

**Aussagekräftiger Gegenfall A05-P2:** Die direkte wechselseitige Graphkopplung `X↔Y` bleibt erhalten. Dennoch wird `J_bi(XY)=0`, weil der Einfluss des zufälligen `E` beim verwendeten Informationsprotokoll gemittelt wird. **Score null ist nicht gleich physische Entkopplung.**

**Dynamischer Gegenfall A05-P3:** Eine aktive Rückkopplung über `E` erweitert die SCC auf `{X,Y,E}`. Das zeigt eine veränderte *kausale* Gruppierung, **nicht** eine beobachtete Verschmelzung von Erlebniszentren.

**Verdeckte Dynamik:** Bei Normalbetrieb `E=0` liefern `g=0` und `g=1` identische Kernausgaben; erst die zulässige Intervention `do(E=1)` kann sie unterscheiden. Beobachtete Output-Gleichheit entscheidet also die innere Gate-Kausalstruktur nicht.

## Repräsentationen, Makroebenen, Interventionen

- **Lokale Rekodierung:** Bei acht geprüften lokalen Permutationen/Inversionen des Zwei-Bit-Tauschs bleibt `J_bi=1` Bit. Dies ist **kein universelles Invarianztheorem**.
- **Nichtlokale XOR-Koordinate:** Eine gemischte Kodierung liefert unter **neu angenommenen unabhängigen** `do(Z)`-Operationen `J_bi=0`; diese `do(Z)` sind nicht dieselben primitiven lokalen Pin-Eingriffe wie `do(X)` und `do(Y)`. Repräsentationswechsel und Eingriffswechsel dürfen nicht verschmolzen werden.
- **Makro-Projektion:** Parität `X XOR Y` im isolierten Zwei-Bit-Tausch ist **stark lumpabel**, die Projektion nur auf `X` ist es nicht. Mit externer Rückkopplung scheitert auch die XY-Parität als stark lumpable Makrovariable.
- **Grenze:** Starke Lumpability garantiert noch keine passenden *Makrointerventionen* und keine exakte kausale Abstraktion. Eine nützliche Zusammenfassung ist nicht automatisch ein unabhängiger Kausalträger.

## Methodische Konsequenz für die Trägerhypothesen

Ein Vergleich der TK-01–TK-12 sollte (a) physische oder prozessuale Variablen, (b) erlaubte Eingriffe, (c) Umweltmodell, (d) Zeitskala und (e) die Interventionskorrespondenz einer gewählten Makroebene **vorab** spezifizieren. Ein eindeutiger Träger darf **nicht** aus einem frei gewählten Score-Maximum erzwungen werden. Bei nicht vergleichbaren Kandidaten, Gleichstand oder ungeklärter Überlappung ist *keine eindeutige technische Auswahl* (`NICHT_EINDEUTIG`) ein korrektes Ergebnis. Das schließt die Möglichkeit von Erleben weder ein noch aus.

Die vier A-05-Rivalen **ORG** (intrinsische Kausalorganisation), **CON** (Kontextorganisation), **BPHY** (körperlich-materielle Trägergrenze) und **FUND** (fundamentale Phänomenalität mit eigener Bindungsregel) werden **nicht** durch die Toy-Resultate gegeneinander entschieden. Vor allem sind `E_ph` (Existenz möglichen Erlebens) und `U_E` (Einheit eines Erlebnissubjekts) getrennte offene Brücken.

## Prüfstatus, Gegenargumente und Grenzen

Das unveränderte interne Skript `13_A05_Reproduzierbare_Tests.py` wurde am 13.12.2026 mit Python-Standardbibliothek ausgeführt: **20 Assertions PASS**, neu generiertes JSON und CSV **byteidentisch** zu `14_A05_Resultate.json` bzw. `15_A05_Fallmatrix.csv`. Das öffentliche Forschungspapier enthält **keinen vollständigen Quellcode**; unabhängige Replikation anhand der Veröffentlichung allein ist noch nicht möglich. Die Ursprungsarchive bleiben intern; ein externer Audit wird nicht behauptet.

Es gab **keine reale Messung** an digitaler Hardware, GPUs/LLMs, kein geprüftes physisches Interventionsbudget und keine phänomenalen Labels. Für reale Systeme sind Material-/Energie-Nebenwirkungen, Timing, Messfehler, echte Makro-do-Implementierbarkeit und insbesondere die Bindungsbrücke offen. Ein kausal plausibles Modell ist nicht notwendig ein erlebendes System.

**Provenienz:** Internes Archiv `A_A05_v1.9_20261123.zip`, neue A-05-Dateien 02–10 und 12–16, reproduzierbares Skript und Ergebnisdateien. Ergänzend [AW-006](AW-006_Simulation_Grenzen.md) (A-04-Gegenfälle), [AW-003](AW-003_Traeger_Individuation.md) (Trägerinventar), [AW-005](AW-005_Axiomatik_Bruecken.md) (Erlebnisbrücken), [Evidenzstatus](../EVIDENCE_STATUS.md), [Quellen](../SOURCES.md). Externe Methodenbezüge sind im Quellenregister als **historisch referenziert**, nicht als in dieser Veröffentlichung systematisch geprüft, ausgewiesen.
