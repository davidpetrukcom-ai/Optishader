# OptiShader (Pojarush Mod)

Ein leichtgewichtiger **Pojarush / Horizon WebAssembly-Mod** (`api = "0.1"`), der speziell auf höhere und stabilere FPS beim Spielen mit Shadern ausgelegt ist.

## Enthaltene Features

1. **Ein-Knopf-Shader-Toggle (`K`)**
   - Schaltet das aktive Shader-Pack mit einem einzigen Tastendruck sofort aus oder wieder ein (`ui::shader_pack` / `ui::set_shader_pack`).
   - Merkt sich das zuletzt genutzte Shader-Pack dauerhaft über `storage`.
2. **Dynamische Auflösung / Upscaler-Steuerung**
   - Nutzt `render::set_upscaler`, um die Render-Auflösung (25–100 %), Schärfe und optional Frame-Generation zu steuern.
3. **Untergrund-Sparmodus mit 5-Block-Puffer**
   - Prüft über `game::block`, ob sich der Spieler unter mehr als 5 Blöcken Decke befindet.
   - Die ersten **5 Blöcke** unter der Oberfläche bleiben unangetastet; erst darunter werden Optionen wie `renderDistance`, `entityDistanceScaling` oder `particles` über `settings::set_option` automatisch gedrosselt.
4. **Live-FPS- & Bottleneck-HUD**
   - Zeigt kompakte FPS-, 1%-Low- und Status-Infos (Shader AN/AUS, Render-Scale, Untergrund-Modus) über `render::frame_stats` und `render::set_hud`.
5. **Einstellungen & Commands**
   - Einstellungsseite in **Options > Mods > OptiShader** (`ui::set_settings`).
   - Chat-Command `/optishader` (`toggle`, `scale <25-100>`, `cave`, `hud`, `status`, `reload`).

## Hinweis zu API-Grenzen (Pojarush WASM)

Da Pojarush-Mods als WebAssembly ohne Mixins laufen (`docs/10-limits.md`), können sie **nicht** direkt in die internen Fragment-Shader oder das Chunk-Culling des Spiels eingreifen. Funktionen wie echtes *Pro-Chunk-Verpixeln* oder *Untergrund-Lichtberechnung im Shader kappen* werden deshalb über die offiziellen Pojarush-APIs (`render::set_upscaler` und `settings::set_option`) bestmöglich angenähert.

## Bauen

Lokal mit installiertem `cargo-horizon-mod`:

```bash
cargo horizon-mod build
cargo horizon-mod check target/horizon-mod/*.hmod
```

Oder automatisch über GitHub Actions (`.github/workflows/rust.yml`).
