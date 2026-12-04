# Handoff für Grok – Playtest 0.1.56

Stand: 4. Dezember 2026. Auftrag: aktuellen geprüften Playtest veröffentlichen und diese Übergabe erstellen. Dieses Dokument erteilt keinen automatischen Auftrag für weitere Features oder Releases.

## Einstieg

- Spielbranch: `codex/open-world-rostoede`.
- Quellcommit der Exporte: `573e51686c829aa1fc37d7d75c9be1260c2d186f`.
- Integration der zusammenhängenden Welt: `6f96497c`.
- Version: 0.1.56 (Dateiversion 0.1.56.0); Koop-Protokoll **79**, EOS-Bucket `CHOBUTAI-79-`.
- Veröffentlichungsziel: https://github.com/bvultrex/Sparkz-in-the-Dust-Playtest/releases/tag/v0.1.56
- Dieses öffentliche Repo enthält Spielpakete und Dokumentation; es ist **kein Quellcode-Mirror**. Der vollständige Spielquellcode liegt im lokalen Projekt „Sparkz in the Dust - Current“. Den älteren Ordner „Action RPG“ nicht versehentlich als Arbeitskopie verwenden.

## Verbindlicher Nutzerwunsch und umgesetzter Stand

Titan-Schrottplatz und Turm/Labyrinth sind eine **zusammenhängende Open-World-Vergrößerung ohne Gebietswechsel**. Keine Rückkehr zur separaten POI-Reiselösung. Die Rostöde misst jetzt 300 × 232 m; der ursprüngliche 160 × 90-m-Teil behält seine Koordinaten und gebackenes Terrain.

Ringfilter: Ursprung (0,100), Größe 128 × 128 m, Eingang (30,118). Westtrasse über (3,94) und (25,110). Exakte gelieferte Labyrinthgeometrie mit 7.575 Wandrechtecken; kein Ersatz durch erfundene Ringwege. 30-m-Turm mit 144 echten Stufen und vier Windungen; Plattform/Beute auf 26 m. NPCs Mara/Ivo, fünf Gegner, Dekoration und kamerabasiertes Freistellen der Wände. Zwei erreichbare Schalter versorgen das Terminal direkt an der Turmtür; Türplatine und Stromfreigaben bleiben gespeichert. Oben einmalige Beute; vorhandene Save-Fehler-Rücknahme erhalten.

Zerlegehof Neun: Ursprung (180,8), Größe 110 × 90 m. Zugang über die südliche Schwerlasttrasse (155,94) → (175,104) → (235,104) → Tor (235,92). Titan steht lokal (66,34), global (246,42). Kampf bewusst an der Sicherheitskonsole aktivieren; im Koop müssen alle Spieler im markierten Südbereich stehen. Bestehende drei Phasen, begrenzte Sentinel-Drohnen, Deckungen, Bossmusik „Biomechanical Titan“, Angriffs-GFX und Kamera-Shake bleiben aktiv. Nur Teilnehmer werden lokal an den Kampf gebunden; globale Grenzen und fremde Open-World-Gegner bleiben erhalten. Sieg gibt einmalige gespeicherte Belohnung.

Globale Dither-/Schattenpolitik, Ruß-Modell mit Atemschutz, Guns for Hire, Partyverwaltung mit insgesamt vier Plätzen, Tag/Nacht und feste Respawns sowie vollständiger Open-World-Zufallsloot aus vorherigen Releases bleiben erhalten. Neuer 7,2-s-Logo-Reveal samt Runtime-Assets ist im aktuellen Export enthalten; Ladeindikator bleibt animiert.

## Wichtige Architektur und Dateien im Spielprojekt

- `scripts/open_world_expansion.gd`: Platzierung, Verbindungswege, zusätzliche Bodenflächen, Sichtbarkeit und Komponentenverwaltung.
- `scripts/open_world_extension_space.gd`: lokale Autorenkoordinaten → globale unkomprimierte Welt (24 Einheiten/m); eigene Kollisionskörper statt Überschreiben der gesamten Weltkollision.
- `scripts/open_world_extended_expedition.gd`: gemeinsamer Kampf mit Ringfilter- und Titan-Diensten. Clients konstruieren beide bereits vor dem ersten Netzwerkpaket.
- `scripts/open_world_extended_space.gd`: Navigations-/Sichtlinienadapter.
- `scripts/open_world_titan_encounter.gd`: bewahrt globale Sektorgrenzen um vorhandene Titan-Operationen.
- `scripts/ring_filter_motion.gd`: echte native Turmphysik und Registrieren/Entfernen beim Überqueren der Gebietsgrenze. Mehrere Höhen über gleichem X/Z nicht auf eine simple Höhenkarte reduzieren.
- `scripts/world_circuit_catalog.gd` / `coop_circuit.gd`: gemeinsame Weltkoordinaten und Host-Autorität für das Türterminal.
- `scripts/titan_combat_view.gd`: keine doppelten Standard-Projektil-/Drohnen-Renderings in der gemeinsamen Welt.
- `export_presets.cfg`: **Labyrinth-layout.json ausdrücklich einschließen**; ebenso Logo-PNG/JSON/WAV. Nicht nur aus funktionierenden Editor-Vorschauen auf einen korrekten Export schließen.
- `docs/open-world/contiguous-expansion/README.md`: lokale technische Details, Prüfungen und native Screenshots.

Unveränderte Originalassets: `assets/open-world/ring-labyrinth-v1/` und `assets/titan-combat/`. Native +X/+Z-Autorenkoordinaten benötigen den vorhandenen Yaw-PI-Adapter. READY-/Originaldateien nicht für Laufzeitintegration überschreiben.

## Prüfungen und Grenzen

Quellstand: 29 native Solo-Prüfungen einschließlich Koordinaten/Mausprojektion, Physikgrenze, Türplatine, einmaligem Loot, allen Titanphasen, Abbruch, Sieg und erneutem Weltbesuch bestanden. Zusätzlicher tatsächlicher Laufweg über beide Trassen bestanden. Zwei native Host/Gast-Prozesse bestätigen Turmhöhe, Titanphasen, Drohne, Sieg, erhaltene fremde Gegner und unveränderte Ortsrevision. Zweiter Host/Gast-Test bestätigt Gast-UI der Türplatine, beide Schalter, Stromverlust und persistente Türfreigabe. Bestehende Titan-Suite 79 Prüfungen; vollständiger Studio-/Titelstart bestanden.

Leistungsprobe bei aktiver Gesamtsimulation auf RTX A4500: alter Bereich 31,2 FPS; Ringfilter 31,8; Schrottplatz 27,2; Rückkehr 29,6. Knotenzahl kehrt auf 12.468 zurück, im Ringfilter genau ein zusätzlicher Spieler-Capsule-Proxy. **Kein 60-FPS-Nachweis und kein Langzeit-Leaktest.** Die isolierte Ringfilter-Szene ist wesentlich schneller als die vollständige Weltsimulation. Allgemeine Simulations-/Renderoptimierung bleibt ein sinnvoller nächster Schwerpunkt; vorhandene Ruhe-/Animationsoptimierungen nicht zurücknehmen.

Für die tatsächlichen exportierten Pakete gelten die abschließenden Prüfberichte im Release (`PRUEFUNG.json`, `BUILD.json`, `FILES.sha256`) und `SHA256SUMS.txt`. Linux wird exportiert, aber auf diesem Windows-Host nicht nativ getestet. Lokaler Host/Gast ist kein Zwei-PC-Internet-/EOS-Relay-Nachweis. Keine vollständige manuelle Spielabnahme behaupten.

## Reproduktion / Einstieg zum nächsten Auftrag

Im richtigen Spielprojekt:

```powershell
Godot_v4.7.2-stable_win64.exe --path . --script tools/test_contiguous_world.gd -- --walk --capture
Godot_v4.7.2-stable_win64.exe --path . --script tools/test_coop_contiguous_world.gd -- --host
Godot_v4.7.2-stable_win64.exe --path . --script tools/test_coop_contiguous_world.gd
```

Remote-Türprüfung: `test_coop_contiguous_gate.gd` jeweils Host/Gast. Leistung: `benchmark_contiguous_world.gd`. F6-Vorschau `open_world_expansion_preview.tscn` nutzt die echte gemeinsame Welt mit separatem Test-Spielstand. Die älteren Ringfilter-/Titan-F6-Szenen sind weiterhin Komponentenprüfungen, keine Live-Reisewege.

Die nächsten Features erst aus einem neuen Nutzerauftrag ableiten. Vor Performanceumbauten vergleichbare Messungen mit aktiver Simulation und identischer Kamera aufnehmen; Solo, Koop, Turmhöhen und alle Titanphasen anschließend absichern. Vier Partyplätze bleiben verbindlich. Weitere Rätsel wurden in der Nutzerpriorität hinter Open-World-Ausbau und Spielerfeedback gestellt.

## Arbeitskopie und Release-Hygiene

Vorhandene editorseitige Formatierungs-/Importabweichungen wurden nicht pauschal verworfen. `PRUEFUNG.json` dokumentiert Abweichungen des Export-Arbeitsbaums. Nicht wahllos `git add .`, keine fremden laufenden Godot-Instanzen schließen, keine persönlichen Spielstände für Tests überschreiben. EOS-Konfigurationswerte niemals ins öffentliche Repo, Handoff oder Log kopieren. Die Pakete enthalten die vorgesehene Spielclient-Konfiguration; diese ist kein persönliches Authentifizierungstoken.
