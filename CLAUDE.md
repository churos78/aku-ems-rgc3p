# CLAUDE.md – Aku EMS RGC3P

Řízení výkonu patrony v akumulační nádrži (AKU) pomocí ESP32 + 3fázového SSR s fázovým řízením. Komunikace s Home Assistant, data z Victron Cerbo GX (integrace sfstar/hass-victron). Odpovídej česky.

## Hardware (stav k firmware v4.1)
- Řídicí jednotka: DIN module SB (ESP32, esp-idf, ethernet LAN8720), OK1HRA.
- SSR: Carlo Gavazzi RGC3P60V20EDP, řídicí vstup 0–10 V (A4 = signál, A1 = GND).
- PWM → 0–10 V: ACE Automation PWM010 (NPN-OC zapojení).
- Napájení: Meanwell 24 V / 0,63 A (na hraně kapacity, při rozšíření HDR-30-24).
- **GPIO12 je fyzicky vadný – nepoužívat.**
- **GPIO13** = SSR PWM výstup (LEDC 2 kHz, pin 4 RJ45, modrá) → PWM010 svorka PWM–.
- **GPIO14** = stavová LED (slow_pwm 1 Hz, pin 2 RJ45).
- GPIO15 = 1-Wire (zatím nevyužito, rezerva pro druhý teplotní senzor).

## Pevná pravidla zapojení (nelámat)
- PWM010 je v NPN-OC zapojení: **PWM– = signál z GPIO13, PWM+ = pevných 24 V** (propojka na +24V svorku).
- **Žádná softwarová inverze** (`inverted: true`) na LEDC výstupu – hardware už logiku obrací, dvojitá inverze dává opak.
- GND Meanwellu, PWM010 a RGC3P (A1) musí být společná.
- GP8101S je z projektu vyřazen (dva poškozené moduly), nevracet se k němu. Poučení viz `docs/CHANGELOG.md`.

## Home Assistant entity
- SOC: `sensor.victron_system_battery_soc_2`
- Teplota AKU: `sensor.teplota_kotelna_p_aku`
- Odběr po fázích (kladná = odběr ze sítě): `sensor.victron_vebus_activein_l1_power_227`, `..._l2_...`, `..._l3_...`
- Bojlery DP (L1) / HP (L2): automatizace v `homeassistant/` (Shelly ON/OFF, SOC > 98 %, vypnutí při odběru > 150 W / SOC < 85 % / přehřátí / západ slunce − 1 h).

## Regulační logika (firmware/rgc3p-ems.yaml)
- Výstup = `max( min(SOC větev, strop), termostat )`; sjednoceno ve scriptu `apply_output`.
- **SOC větev:** aktivní po dosažení 100 %, lineárně v pásmu `SOC KEEP ± SOC SPREAD`, vypne se pod `SOC THRESHOLD`.
- **Termostat:** PID (`climate.pid`), cíl 65 °C, koeficienty čekají na autotuning.
- **Teplotní pojistka (v4.1):** solární větev se vypne nad *MAX teplota AKU* (70 °C), znovu po poklesu o hysterezi (3 °C); bez platné teploty je blokovaná.
- **Limiter odběru po fázích (v4.0):** když nejhorší fáze překročí práh (75 W) po prodlevu (6 s), sníží se strop patrony (gain 0,8), drží 60 s, pak +1 % / 2 s. Patrona je symetrická, ubírá na všech fázích. **Failsafe:** nedostupný senzor, odpojené HA nebo 5 min beze změny = strop 0.
- Termostat limiter omezuje jen při zapnutém přepínači *Limiter omezuje i termostat* (výchozí OFF).
- Manuální POWER OUT (obě regulace vypnuté) se limiterem neomezuje.

## Pravidla pro práci
- Firmware je **jediný soubor** `firmware/rgc3p-ems.yaml`. Verze se mění jen v `substitutions: fw_version` (propaguje se do project.version, logu i webového senzoru).
- Každá změna firmwaru = nový záznam v `docs/CHANGELOG.md` + řádek v tabulce verzí v README + hlavička v YAML.
- Nesahat na failsafe logiku limiteru ani na teplotní pojistku bez výslovného zadání; při změně vždy popsat dopad na bezpečnost (přehřátí nádrže, odběr ze sítě).
- Po každé nasazené verzi: commit + push do GitHubu (repo churos78/aku-ems-rgc3p je zdroj pravdy sdílený s claude.ai projektem).
- Po změně firmwaru: `esphome config` pro validaci; nasazení přes OTA (`http://[IP-ESP32]/update`) provádí uživatel.
- `text_sensor.template` s `update_interval: never` vyžaduje ruční `publish_state`, jinak zůstane „NA“.
- Multimetr na PWM ukazuje průměr, ne špičku – nevyvozovat z něj chybu signálu.
- Při měření na malých DPS používat ochranné hroty.

## Struktura repa
```
├── CLAUDE.md
├── README.md
├── firmware/rgc3p-ems.yaml
├── homeassistant/boilery-pri-prebytku.yaml
├── docs/CHANGELOG.md, docs/TODO.md
└── hardware/wiring-notes.md
```

## Kde pokračovat (viz docs/TODO.md)
1. Naladit limiter po nasazení (log `ZÁSAH`, `STROP`; práh, prodleva, držení stropu).
2. Ověřit, jak často sfstar/hass-victron obnovuje fázové senzory (cíl ≤ 5 s); při pomalém intervalu zvážit přímé Modbus TCP z ESP.
3. PID autotuning (`esphome.rgc3p_ems_climate_pid_autotune`), pak aktualizovat kp/ki/kd a vydat novou verzi.
4. Ověřit kalibraci trimru OUT ADJ na PWM010 (přesně 10,0 V při POWER OUT = 1.0).
5. Nahradit 4 staré HA automatizace bojlerů souborem `homeassistant/boilery-pri-prebytku.yaml`.
6. `restore_value: true` pro SOC KEEP/THRESHOLD/SPREAD po ověření stability.

## Související projekt
Plán lokálního AI agenta na serveru ASUS PN40 (Debian 13, Docker) – popsat samostatně v `docs/` a sem doplnit odkaz.
