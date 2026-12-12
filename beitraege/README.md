# Beiträge: fehlende Kapitel als Bausteine

Hier landen neue Bausteine für den Tabellenbaum (https://svenniew.github.io/Tabellenbaum/).
Welche Bücher/Kapitel fehlen, steht auf der Seite unter **Quellen → Übersicht**.

## Ohne GitHub
Text oder Datei per Teams-Nachricht an svenniew schicken (Mitschüler wissen, wer das ist).
Fotos von Buchseiten nur so – privat, nie öffentlich posten.

## Mit GitHub (Mensch oder KI mit GitHub-Zugang)
1. Dieses Repo forken.
2. Neue Datei `beitraege/<FACH>-<thema>.md` anlegen, z. B. `beitraege/FuW-drehen.md`.
3. Pull Request öffnen; in die Beschreibung: Buch, Auflage, Kapitel, Seiten.
4. `index.html` nicht ändern – die Seite wird aus den Bausteinen gebaut.

## Regeln
- In eigenen Worten zusammenfassen, nicht abschreiben. Keine Buchfotos oder Scans (Repo ist öffentlich).
- Nichts erfinden. Unleserliches oder Fehlendes: `[UNKLAR: Grund]`.
- Eigenes Wissen, das nicht aus dem Buch kommt: `[ERGÄNZT: Grund]`.
- Immer die Buchseite angeben.
- Keine Namen von Lehrern, Schulen oder Mitschülern.

## Format
Fach-Kürzel siehe Seite „Fächer“ (z. B. PuG, FuW, KuD, WBL, EuK, HvP, BM, QM). Nummer als `XX` lassen.

```markdown
## FuW-XX | Drehen – Schnittgrößen
gruppe: Kapitelname aus dem Buch
tag: Azubi
voraussetzung: –
kurz: Ein Satz, der kurz wiedergibt, worum es geht

**Buch S. 123–125:** Zusammenfassung …

| Größe | Formel | Einheit |
|---|---|---|
| Schnittgeschwindigkeit | v_c = π · d · n | m/min |
```

- `tag`: `Azubi`, `Techniker` oder `beides`
- `voraussetzung`: `–` oder IDs, auf denen das Thema aufbaut (z. B. `TM-03, WBL-12`), mehrere mit Komma
- Formeln: `v_c` wird tiefgestellt, `x^2` hochgestellt; Brüche als `[[Zähler || Nenner]]`
