# Hydraulikschema

Windows-App zum Zeichnen von Hydraulikschemata (Heizung, Sanitär, Solar) mit automatischer Materialliste.

- Symbole anklicken und auf die Fläche setzen, Leitungen rechtwinklig zeichnen (Vorlauf, Rücklauf, Kaltwasser, Warmwasser, Zirkulation, Gas)
- Leitungen hängen an den Anschlüssen und wandern beim Verschieben mit
- Materialliste: Bauteile werden gezählt, Rohrlängen nach Maßstab summiert, Bögen und T-Stücke automatisch, eigene Positionen
- Export CSV (Excel), eigener Reiter Druckvorschau: je Blatt eigenes Papier (A-, B-, C-Reihe) und Ausrichtung, Druck im Maßstab (automatisch größtmöglicher Maßstab oder eigener) mit Maßstabsleiste, Verteilungsplan automatisch optimal, schwarz-weiß, Schriftfeld mit Firmenlogo
- Einrasten: Bauteil über eine Leitung ziehen = wird eingesetzt und verbunden; Anschluss an Anschluss; Alt = frei setzen
- Solarkollektor als Flach- oder Röhrenkollektor mit Anzahl und Fläche
- Warmwassermischer thermostatisch (mechanisch) oder elektromotorisch
- Hausanschluss vom Netzbetreiber (Kaltwasser oder Gas) als Anfang der Leitung
- Warmwasserbereiter (Elektro-/Gas-Durchlauferhitzer, Boiler, WW-Wärmepumpe) und Mischbatterien mit WW/KW
- Projekte als `.hydraulik`-Datei speichern und öffnen
- Speicher und Weiche: Größe, Anschlüsse links/rechts/oben/unten einzeln an/aus, bis zu 2 Wärmetauscher-Wendeln; Elektro-Heizpatrone
- Heizungsverteilung: Verteilerbalken, Heizkreisgruppen ungemischt/gemischt, FBH-Verteiler, Heizkörperverteiler
- Standkessel, Wandtherme, Wärmepumpe mit wählbaren Anschlüssen (Heizung, 2. Heizkreis, Speicherladung, Kombi KW/WW)
- Wendeln als Heizwendel oder Trinkwasserwendel; Hygienespeicher und Kombispeicher als Vorlage
- Planblätter „Verteilungsplan Heizung“ und „Wasserverteilungsplan“ mit Stockwerks-Assistent: Geschosse, Heizraum, Heizkreise, Verteiler, Räume, Kalorienzähler; Hausanschluss, Steigleitungen KW/WW/Zirkulation, Wasserzähler je Einheit, Zirkulation vor dem WW-Zähler oder mit Zirkulationszähler
- Gasverteilungsplan (UNI 7129 / UNI 11528): Zähler oder GPL-Tank, Hauptabsperrhahn, Isolierstück, Druckmessstutzen, Verlegeart je Abschnitt, Geräte mit Absperrhahn, Normen-Check als Planungshilfe
- Schema-Assistent / Vorlagen: einfache Schemen aus Wärmeerzeuger (auch Elektro-Durchlauferhitzer und Hybrid Wärmepumpe + Gas), Speicher, Heizkreisen und Warmwasser zusammenstellen; Standard-Vorlagen und eigene Vorlagen speichern, umbenennen, löschen, exportieren und importieren
- Hilfslinien (z. B. Geschossdecken), zählen nicht in der Materialliste
- Gleiche Bauteile auf Schema und Verteilungsplan werden in der Materialliste nur einmal gezählt (einstellbar)
- Solarpumpengruppe (Solarstation) und Kessel-Rücklaufanhebung (thermisch oder mit Mischer) als Baugruppen
- Baugruppen in der Materialliste als 1 Position, in Einzelteile aufgelöst oder je Baugruppe wählbar

## Tastenkürzel
V Auswahl · L Leitung · T Text · R drehen · M spiegeln · Entf löschen · Strg+Z/Y · Strg+D duplizieren · Strg+S speichern · Esc abbrechen · Mausrad zoomen · Leertaste oder mittlere Maustaste + ziehen = verschieben

## Neue Version veröffentlichen
1. Version in `src-tauri/tauri.conf.json` erhöhen (z. B. 1.0.1).
2. Änderung auf `main` hochladen – der Build startet automatisch und legt Tag und Release selbst an.
3. Installierte Apps bieten das Update beim nächsten Start an.

## Einmalig einrichten (GitHub → Settings → Secrets and variables → Actions)
- `TAURI_SIGNING_PRIVATE_KEY` = Inhalt der Datei `hydraulikschema.key` (NICHT ins Repository hochladen)
- `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` wird nicht gebraucht (Schlüssel hat kein Passwort) – nicht anlegen
- Speichern, Öffnen und Exportieren starten immer auf dem Desktop
- Heizen und Kühlen: Leitungsarten Heiz-/Kühlwasser, Kühlwasser und Kondensat; Symbolgruppe Kühlen (Kältemaschine, Heiz-/Kühl- und Kältepuffer, Umschaltventil, Gebläsekonvektor, Kühlregister, Kühldecke, Taupunktwächter, Raumfühler, Siphon, Kondensatpumpe); Schema-Assistent mit 2-Leiter, 4-Leiter und Systemtrennung; Kältedämmung in der Materialliste
- Abgleich Schema ↔ Verteilungsplan (Heizkreise vergleichen und übernehmen); mehrere Heizkörper / Gebläsekonvektoren platzsparend als ein Symbol mit Anzahl
- Anlagen-Assistent: Schema-Assistent und Stockwerks-Assistent zusammengelegt – eine Eingabe für Schema und alle Verteilungspläne, Vorlagen speichern die ganze Anlage
- Aufgeräumte Oberfläche: Datei-Menü, Werkzeugleiste in einer Zeile, einklappbare Symbolgruppen mit „Zuletzt verwendet“, Eigenschaften nur bei Auswahl
