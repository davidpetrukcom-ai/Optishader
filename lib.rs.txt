use horizon_mod_sdk::{
    Mod, Registration, chat, game, hud, input, render, settings, storage, ui,
};

const KEY_TOGGLE_SHADER: &str = "opti_shader.toggle";
const STORE_LAST_PACK: &str = "last_shader_pack";
const STORE_SCALE: &str = "render_scale";
const STORE_CAVE_OPT: &str = "cave_opt";
const STORE_HUD: &str = "show_hud";

const UI_TOGGLE_SHADER: u32 = 1;
const UI_RELOAD_SHADER: u32 = 2;
const UI_OPEN_PACKS: u32 = 3;
const UI_TOGGLE_CAVE: u32 = 4;
const UI_TOGGLE_HUD: u32 = 5;
const UI_SCALE_100: u32 = 10;
const UI_SCALE_85: u32 = 11;
const UI_SCALE_75: u32 = 12;
const UI_SCALE_60: u32 = 13;

/// Anzahl der Blöcke über dem Spieler, die an der Oberfläche normal bleiben (5-Block-Puffer).
const CAVE_BUFFER_BLOCKS: i32 = 5;

pub struct OptiShader {
    last_shader_pack: String,
    render_scale: u32,
    cave_opt_enabled: bool,
    show_hud: bool,
    in_cave_mode: bool,
    surface_render_distance: Option<String>,
    tick_counter: u64,
}

impl OptiShader {
    fn load_string(key: &str) -> Option<String> {
        storage::get(key).and_then(|bytes| String::from_utf8(bytes).ok())
    }

    fn save_string(key: &str, value: &str) {
        let _ = storage::set(key, value.as_bytes().to_vec());
    }

    fn save_settings(&self) {
        Self::save_string(STORE_LAST_PACK, &self.last_shader_pack);
        Self::save_string(STORE_SCALE, &self.render_scale.to_string());
        Self::save_string(STORE_CAVE_OPT, if self.cave_opt_enabled { "1" } else { "0" });
        Self::save_string(STORE_HUD, if self.show_hud { "1" } else { "0" });
    }

    fn apply_upscaler(&self) {
        if self.render_scale >= 100 {
            render::set_upscaler(None);
        } else {
            render::set_upscaler(Some(render::Upscaler {
                render_scale: self.render_scale.clamp(25, 100),
                temporal: true,
                sharpness: 0.35,
                frame_generation: 0,
            }));
        }
    }

    fn toggle_shader(&mut self) {
        let current = ui::shader_pack();
        if !current.is_empty() {
            // Aktiven Shader merken und ausschalten
            self.last_shader_pack = current;
            Self::save_string(STORE_LAST_PACK, &self.last_shader_pack);
            ui::set_shader_pack("");
            chat::show("§e[OptiShader]§r Shader: §cAUS");
        } else {
            // Zuletzt genutzten oder ersten verfügbaren Shader aktivieren
            let target = if !self.last_shader_pack.is_empty() {
                self.last_shader_pack.clone()
            } else {
                ui::shader_packs().into_iter().next().unwrap_or_default()
            };

            if target.is_empty() {
                chat::show("§e[OptiShader]§r Kein Shader-Pack im shaderpacks-Ordner gefunden.");
            } else {
                self.last_shader_pack = target.clone();
                Self::save_string(STORE_LAST_PACK, &self.last_shader_pack);
                ui::set_shader_pack(&target);
                chat::show(&format!("§e[OptiShader]§r Shader: §aAN§r ({})", target));
            }
        }
    }

    fn is_deep_underground(&self) -> bool {
        let Some(player) = game::get_player() else {
            return false;
        };
        let px = player.x.floor() as i32;
        let py = player.y.floor() as i32;
        let pz = player.z.floor() as i32;

        // Prüfe, ob über dem Spieler mehr als CAVE_BUFFER_BLOCKS feste Blöcke liegen
        let mut solid_above = 0;
        for dy in 2..=12 {
            if let Some(block) = game::block(px, py + dy, pz) {
                if !block.contains("air") && !block.contains("cave_air") && !block.contains("water") {
                    solid_above += 1;
                }
            }
        }
        solid_above > CAVE_BUFFER_BLOCKS
    }

    fn update_cave_mode(&mut self) {
        if !self.cave_opt_enabled {
            if self.in_cave_mode {
                self.restore_surface_settings();
            }
            return;
        }

        let deep = self.is_deep_underground();
        if deep && !self.in_cave_mode {
            // Aktuelle Sichtweite sichern und im Untergrund reduzieren
            self.surface_render_distance = settings::get_option("renderDistance");
            let _ = settings::set_option("renderDistance", "6");
            let _ = settings::set_option("particles", "minimal");
            self.in_cave_mode = true;
            chat::show("§e[OptiShader]§r Untergrund-Sparmodus §aaktiv§r (5-Block-Puffer überschritten).");
        } else if !deep && self.in_cave_mode {
            self.restore_surface_settings();
            chat::show("§e[OptiShader]§r Oberfläche erkannt – normale Sichtweite wiederhergestellt.");
        }
    }

    fn restore_surface_settings(&mut self) {
        if let Some(dist) = self.surface_render_distance.take() {
            let _ = settings::set_option("renderDistance", &dist);
        }
        let _ = settings::set_option("particles", "all");
        self.in_cave_mode = false;
    }

    fn update_hud(&self) {
        if !self.show_hud {
            hud::clear();
            return;
        }

        let stats = render::frame_stats();
        let shader_state = if ui::shader_pack().is_empty() {
            "AUS"
        } else {
            "AN"
        };
        let cave_tag = if self.in_cave_mode { " | Cave-Opt" } else { "" };
        let line = format!(
            "OptiShader | {} FPS (1%: {}) | Shader: {} | Scale: {}%{}",
            stats.fps, stats.low, shader_state, self.render_scale, cave_tag
        );
        hud::set_text(&line);
    }

    fn build_settings_ui(&self) {
        let shader_on = !ui::shader_pack().is_empty();
        let widgets = vec![
            ui::Widget::Text(ui::TextWidget {
                id: 100,
                text: format!(
                    "Shader: {} | Scale: {}% | Untergrund-Opt (5-Block-Puffer): {}",
                    if shader_on { "AN" } else { "AUS" },
                    self.render_scale,
                    if self.cave_opt_enabled { "AN" } else { "AUS" }
                ),
                color: 0xFFFFFF,
            }),
            ui::Widget::Button(ui::ButtonWidget {
                id: UI_TOGGLE_SHADER,
                label: if shader_on {
                    "Shader ausschalten (Taste K)".into()
                } else {
                    "Shader einschalten (Taste K)".into()
                },
            }),
            ui::Widget::Button(ui::ButtonWidget {
                id: UI_RELOAD_SHADER,
                label: "Shader neu laden".into(),
            }),
            ui::Widget::Button(ui::ButtonWidget {
                id: UI_OPEN_PACKS,
                label: "Shader-Packs öffnen".into(),
            }),
            ui::Widget::Button(ui::ButtonWidget {
                id: UI_TOGGLE_CAVE,
                label: format!(
                    "Untergrund-Sparmodus: {}",
                    if self.cave_opt_enabled { "AN" } else { "AUS" }
                ),
            }),
            ui::Widget::Button(ui::ButtonWidget {
                id: UI_TOGGLE_HUD,
                label: format!("FPS-HUD anzeigen: {}", if self.show_hud { "AN" } else { "AUS" }),
            }),
            ui::Widget::Button(ui::ButtonWidget {
                id: UI_SCALE_100,
                label: "Render-Scale: 100% (Scharf)".into(),
            }),
            ui::Widget::Button(ui::ButtonWidget {
                id: UI_SCALE_85,
                label: "Render-Scale: 85% (Ausgewogen)".into(),
            }),
            ui::Widget::Button(ui::ButtonWidget {
                id: UI_SCALE_75,
                label: "Render-Scale: 75% (Performance)".into(),
            }),
            ui::Widget::Button(ui::ButtonWidget {
                id: UI_SCALE_60,
                label: "Render-Scale: 60% (Max FPS)".into(),
            }),
        ];
        ui::set_settings(&widgets);
    }
}

impl Mod for OptiShader {
    fn init() -> Result<(Self, Registration), String> {
        let last_shader_pack = Self::load_string(STORE_LAST_PACK).unwrap_or_default();
        let render_scale = Self::load_string(STORE_SCALE)
            .and_then(|s| s.parse::<u32>().ok())
            .unwrap_or(100)
            .clamp(25, 100);
        let cave_opt_enabled = Self::load_string(STORE_CAVE_OPT)
            .map(|s| s == "1")
            .unwrap_or(true);
        let show_hud = Self::load_string(STORE_HUD).map(|s| s == "1").unwrap_or(true);

        let _ = input::register_key(KEY_TOGGLE_SHADER, "Shader an/aus (OptiShader)", "key.keyboard.k");

        let mod_state = Self {
            last_shader_pack,
            render_scale,
            cave_opt_enabled,
            show_hud,
            in_cave_mode: false,
            surface_render_distance: None,
            tick_counter: 0,
        };
        mod_state.apply_upscaler();
        mod_state.build_settings_ui();

        let reg = Registration::new().command("optishader").on_tick();
        Ok((mod_state, reg))
    }

    fn tick(&mut self, _tick: u64) {
        self.tick_counter += 1;

        for ev in input::poll() {
            if let input::Event::KeyDown(name) = ev {
                if name == KEY_TOGGLE_SHADER {
                    self.toggle_shader();
                }
            }
        }

        // Alle 20 Ticks (ca. 1 Sekunde) Untergrund-Check und HUD aktualisieren
        if self.tick_counter % 20 == 0 {
            self.update_cave_mode();
            self.update_hud();
        }
    }

    fn command(&mut self, name: &str, args: &str) -> Result<Option<String>, String> {
        if name != "optishader" {
            return Ok(None);
        }
        let mut parts = args.split_whitespace();
        match parts.next().unwrap_or("status") {
            "toggle" => {
                self.toggle_shader();
                Ok(None)
            }
            "reload" => {
                ui::reload_shader_pack();
                Ok(Some("Shader-Pack wird neu geladen.".into()))
            }
            "cave" => {
                self.cave_opt_enabled = !self.cave_opt_enabled;
                self.save_settings();
                self.update_cave_mode();
                Ok(Some(format!(
                    "Untergrund-Sparmodus (5-Block-Puffer): {}",
                    if self.cave_opt_enabled { "AN" } else { "AUS" }
                )))
            }
            "hud" => {
                self.show_hud = !self.show_hud;
                self.save_settings();
                self.update_hud();
                Ok(Some(format!(
                    "FPS-HUD: {}",
                    if self.show_hud { "AN" } else { "AUS" }
                )))
            }
            "scale" => {
                let val = parts
                    .next()
                    .and_then(|s| s.parse::<u32>().ok())
                    .ok_or_else(|| "Nutzung: /optishader scale <25-100>".to_string())?;
                self.render_scale = val.clamp(25, 100);
                self.save_settings();
                self.apply_upscaler();
                Ok(Some(format!("Render-Scale auf {}% gesetzt.", self.render_scale)))
            }
            _ => {
                let stats = render::frame_stats();
                let shader = ui::shader_pack();
                Ok(Some(format!(
                    "OptiShader | FPS: {} (1%: {}) | Shader: {} | Scale: {}% | Cave-Opt: {}",
                    stats.fps,
                    stats.low,
                    if shader.is_empty() { "AUS" } else { &shader },
                    self.render_scale,
                    if self.cave_opt_enabled { "AN" } else { "AUS" }
                )))
            }
        }
    }

    fn ui_settings_opened(&mut self) {
        self.build_settings_ui();
    }

    fn ui_select(&mut self, id: u32, _row: u32) {
        match id {
            UI_TOGGLE_SHADER => self.toggle_shader(),
            UI_RELOAD_SHADER => ui::reload_shader_pack(),
            UI_OPEN_PACKS => ui::open_shader_packs(),
            UI_TOGGLE_CAVE => {
                self.cave_opt_enabled = !self.cave_opt_enabled;
                self.save_settings();
                self.update_cave_mode();
            }
            UI_TOGGLE_HUD => {
                self.show_hud = !self.show_hud;
                self.save_settings();
                self.update_hud();
            }
            UI_SCALE_100 => {
                self.render_scale = 100;
                self.save_settings();
                self.apply_upscaler();
            }
            UI_SCALE_85 => {
                self.render_scale = 85;
                self.save_settings();
                self.apply_upscaler();
            }
            UI_SCALE_75 => {
                self.render_scale = 75;
                self.save_settings();
                self.apply_upscaler();
            }
            UI_SCALE_60 => {
                self.render_scale = 60;
                self.save_settings();
                self.apply_upscaler();
            }
            _ => {}
        }
        self.build_settings_ui();
    }
}

horizon_mod_sdk::export_mod!(OptiShader);
