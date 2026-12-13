# AW-006 – Was eine technische Kausalintegrationsmetrik nicht zeigt

**AW-PUB v0.1.0 · 13.12.2026 · Ursprung: A-04 v1.8 (08.11.2026), in dieser Redaktion erneut gerechnet.**
**Art:** Reproduzierbare **Toy-Simulationen** mit endlichen formalen Zustandsräumen; keine Messung von KI-Hardware, Bewusstsein oder Erlebnisvalenz.

## Primärer Erkenntnisgewinn

Ein bestimmtes technisches Integrationsmaß `J_bi` kann von **Zeitfenster, gewählten Variablen und Bedingungen an der Systemgrenze** abhängen. Deshalb darf sein Zahlenwert ohne physisch begründetes Protokoll nicht zum invarianten Indikator phänomenaler Individuation oder KI-Erleben aufgewertet werden.

**Definition im untersuchten Spezialfall:** Für zwei binäre Teile A und B und Gleichverteilung der intervenierten Anfangsbits erfasst `J_bi` den direkten, protokollabhängigen Informationsbeitrag über eine Aufteilung des dynamischen Systems. Es ist **nicht IIT-Φ**, nicht ein Maß für subjektive Intensität und kein allgemeines Bewusstseinsmaß.

## Vier kontrastierende Resultate

| Versuch | Konstruktion | exakt/reproduziert | Bedeutung |
| --- | --- | --- | --- |
| A04-T1 | `T(a,b)=(b,a)` mit Sampling bei 1/2/3/4 Schritten | `J_bi=1/0/1/0` Bit | Zeitgranularität verändert den Proxy bei identischer Dynamik. |
| A04-T2 | derselbe Tausch, bijektiv gemischte Kodierung `Z1=X1 XOR X2`, `Z2=X2` | `1 → 0` Bit | Variablenwahl relevant; gemischte Variablen benötigen ggf. andere physische Interventionen. |
| A04-T3 | Überlappungsnetz `AB`, `BC`, `ABC` | bei Clamping Gleichstand (1/1/1); bei unabhängigem Hintergrund nur `ABC=1` | Grenz-/Exklusionsauswahl hängt vom Umgebungsprotokoll ab. |
| A04-T4 | 4-Zustands-Markovmodell, Mikro- vs. Makro-Intervention | `EI_micro=0,811278…`, `EI_macro=1` Bit; bei angeglichenem Eingriffsensemble `EI_micro=1` | scheinbarer Makrovorteil kann allein aus geänderter Eingriffsverteilung stammen. |

Bei A04-T2 ist **nicht** behauptet, jede beliebige mathematische Kodierung sei gleichermaßen physisch implementierbar. Bei A04-T4 ist `EI` ein **anderes** Maß als `J_bi`; die Werte dürfen nicht vermischt werden. Das Modell widerlegt weder die Datenverarbeitungsungleichung noch pauschal Ansätze kausaler Emergenz.

## Reproduktionsstatus und Umfang

Aus dem internen A-04-Archiv wurde das originale Standardbibliotheks-Skript `10_A04_Reproduzierbare_Skalen_Grenztests.py` unverändert mit einer neuen Ausgabedatei ausgeführt. **18 dokumentierte Assertions bestanden;** das neu erzeugte JSON stimmt strukturell und in den Werten vollständig mit dem archivierten `11_A04_Resultate.json` überein. Das Skript ist nicht Teil dieser öffentlichen, bewusst textzentrierten Erstfassung. Externe Reproduzierbarkeit setzt deshalb gegenwärtig eine separate spätere Freigabe des Codes voraus. **Diese Redaktion hat die Ergebnisse lokal reproduziert, keine unabhängige externe Replikation veranlasst.**

## Offene Gegenfragen

Welche physischen Elementarvariablen und erlaubten Interventionen sind begründet? Gibt es robuste Invarianten über begründete Messprotokolle? Wann ist eine Makrovariable tatsächlich dynamisch geschlossen? Welches eigenständige Bindungsprinzip würde aus einer kausalen Struktur einen subjektiven Träger machen?

**Geltungsgrenze:** Ein negatives Ergebnis gegen die unqualifizierte Deutung *dieses Proxys* ist kein Negativbefund gegen Bewusstsein selbst. Ursprung: A-04 v1.8 `01_Forschungsauftrag…`, `03_Toy_Messreihe…`, `04_Grenzen…`, `07_Brueckenaxiom…`, Script/JSON. Der separate, nun geprüfte A-05/v1.9-Test wird **nicht** als Teil der hier reproduzierten A-04-Zahlen ausgegeben. Er ergänzt die Prüfung in [AW-008](AW-008_Physische_Interventionen_Grenzen.md): Nullwerte trotz bestehender kausaler Rückkopplung, umweltbedingte dynamische SCC-Grenzen und die gesonderte Rolle zulässiger Interventionen. **Auch A-05 ist nur ein formal konstruiertes Toy-Modell**, kein physischer Bewusstseins- oder Valenzbefund.
