# Aku EMS – RGC3P

**Energy Management System pro akumulační nádrž s 3-fázovým SSR relé Carlo Gavazzi RGC3P60V20EDP**

Tato uprava vychází z projektu [DIN module SOLARBEAM](https://remoteqth.com/w/doku.php?id=din-module-sb) a [esphome-solarbeam-version-linear-regulation.yaml](https://github.com/ok1hra/eth-din-dev-kit/blob/main/esphome-solarbeam-version-linear-regulation.yaml)

## Popis

Systém reguluje výkon topné spirály akumulační nádrže Dražice s [TPK 210–12/9 kW](https://www.dzd.cz/prislusenstvi/pro-ohrev-vody/elektricka-topna-jednotka-tpk) při trojfázovém zapojení do trojúhelníku. Využívá 3-fázového SSR relé [RGC3P60V20EDP SSC,V,PA,600V/3x20,OTP](https://www.enika.cz/rgc3p60v20edp-ssc-v-pa-600v-3x20-otp_z19318/), analogový [PWM převedník](https://aceautomation.eu/product/pwm010-5v-24v-pwm-input-to-0-5-10-v-analog-output-converter-module-integrated-din-rail-bracket/) a řídící jednotku ESP32 (DIN module SB), která komunikuje s Home Assistant a čte data z Victron Cerbo GX přes sfstar/hass-victron integraci.

## Hardware

| Komponenta | Model | Stav |
|---|---|---|
| Řídící jednotka | DIN module SB (ESP32) | ✅ funkční (GPIO12 vadný, GPIO13 funkční) |
| 3-fázové SSR | Carlo Gavazzi RGC3P60V20EDP | ✅ funkční |
| PWM → 0–10V převodník | ACE Automation PWM010 | ✅ funkční |
| Napájení | 24V DC [MEAN WELL HDR-30-24](https://www.gme.cz/v/1507412/mean-well-hdr-30-24-spinany-zdroj-na-din-listu) | ✅ funkční |
| Baterie/invertor | Victron Cerbo GX | ✅ online (sfstar/hass-victron) |
| Teplotní senzor | MQTT sensor (Kotelna P AKU) | ✅ funkční |


## Aktuální stav

- **GPIO12** (pin 6 RJ45) – fyzicky vadný, nepoužíván (ověřeno testem – GPIO13 funguje bezchybně)
- **GPIO13** (pin 4 RJ45) – SSR PWM výstup, 2kHz LEDC → ACE PWM010
- **GPIO14** (pin 2 RJ45) – stavová LED, 1Hz, nezávislá na výkonovém PWM
- Firmware **v3.3** nasazen, OTA přes ethernet

## Signálový řetězec

```
ESP32 GPIO13 (LEDC 2kHz, žádná softwarová inverze)
  → pin 4 RJ45 (modrá žíla T568B)
  → ACE PWM010 svorka PWM– (NPN-OC signál)

Meanwell 24V+ → pin 5 RJ45 (bílo-modrá) → ACE PWM010 svorka PWM+
                                           (propojeno s +24V svorkou stejného modulu)
Meanwell GND  → ACE PWM010 svorka –24V

ACE PWM010 OUT+ (0–10V) → RGC3P A4 (řídicí vstup)
ACE PWM010 OUT– (GND)   → RGC3P A1 (GND reference)

Meanwell 24V+ → RGC3P Us+ (napájení modulu)
Meanwell GND  → RGC3P Us– (napájení GND)

→ 3× fáze L1/L2/L3 → spirála AKU nádrže
```

Podrobné zapojení a historie ladění: [hardware/wiring-notes.md](hardware/wiring-notes.md)

## RJ45 konektor (T568B) – využité piny

| Pin | Barva T568B | Funkce | Využití |
|---|---|---|---|
| 4 | Modrá | Stykač1 / GPIO13 | SSR PWM → ACE PWM010 PWM– |
| 5 | Bílo-modrá | 24V DC | ACE PWM010 napájení (+24V a +PWM) |

## ACE PWM010 – zapojení svorek

![ace](hardware/ACE.jpg)

Svorkovnice zleva doprava: `[+OUT] [-OUT] [-24V] [+24V] [+PWM] [-PWM]`

| Svorka | Připojeno | Poznámka |
|---|---|---|
| +OUT | RGC3P A4 | 0–10V řídicí signál |
| –OUT | RGC3P A1 | GND reference |
| –24V | Společný GND | |
| +24V | Meanwell 24V (pin 5 RJ45) | |
| +PWM | propojka na sousední +24V svorku | NPN-OC vyžaduje pevných 24V |
| –PWM | pin 4 RJ45 (modrá, GPIO13) | open-collector signál |

Modul má miniaturní kalibrační **trimr OUT ADJ** (ne jumper) pro doladění přesné hodnoty výstupního napětí – ověřit multimetrem při 100 % výkonu (mělo by být přesně 10,0V).

## RGC3P60V20EDP – zapojení řídicích svorek

| Svorka | Připojeno | Funkce |
|---|---|---|
| A1 | ACE PWM010 OUT– | GND reference 0–10V |
| A4 | ACE PWM010 OUT+ | 0–10V řídicí signál |
| Us+ | Meanwell 24V+ | Napájení modulu |
| Us– | Meanwell GND | Napájení GND |

## LED indikace (DIN module SB)

Od USB nahoru:

| LED | Barva | Funkce | Stav |
|---|---|---|---|
| 1 | Zelená | Napájení | Svítí = OK |
| 2 | Červená | Pojistka | Nesvítí = OK |
| 3 | Červená | SSR/GPIO12 | Svítí trvale (GPIO12 vadný, floating HIGH) |
| 4 | Červená | Stykač1/GPIO13 | Jas úměrný výkonu (2kHz PWM – oko vnímá jako plynulé stmívání, ne blikání) |
| 5 | Červená | Stykač2/GPIO14 | Nesvítí = vypnuto · bliká 1×/s = reguluje · svítí trvale = plný výkon |

## Victron integrace

- Integrace: [sfstar/hass-victron](https://github.com/sfstar/hass-victron)
- SOC entita: `sensor.victron_system_battery_soc_2`
- Teplota AKU: `sensor.teplota_kotelna_p_aku`

## Regulační logika

### SOC regulace (solární přebytek)
1. Baterie dosáhne 100 % → nastaví `full_soc_reached = true`
2. Lineární regulace výkonu v pásmu `SOC_KEEP ± SOC_SPREAD`
3. SOC klesne pod `SOC_THRESHOLD` → regulace se deaktivuje

### PID termostat
- Cílová teplota nastavitelná přes HA / web UI
- PID s autotuningem (spustit po instalaci)
- Koeficienty po autotuning aktualizovat v YAML

### Kombinace
Výstup = `max(PID_výstup, SOC_výstup)` – vyhrává vyšší požadavek.

## Webové rozhraní

```
http://[IP-ESP32]
```

## OTA aktualizace

```
http://[IP-ESP32]/update
```

## Struktura repozitáře

```
├── README.md                    ← tento soubor
├── firmware/
│   └── rgc3p-ems.yaml           ← aktuální firmware (jediný zdroj pravdy)
├── docs/
│   ├── CHANGELOG.md             ← historie verzí + poučení z GP8101S
│   └── TODO.md
└── hardware/
    └── wiring-notes.md          ← detailní zapojení, historie ladění
```

Firmware se od v3.3 verzuje jen v jednom souboru (`firmware/rgc3p-ems.yaml`) – historii jednotlivých verzí sleduje git log a [CHANGELOG.md](docs/CHANGELOG.md), takže není potřeba udržovat samostatné `version-N.yaml` soubory.

## TODO

Aktuální seznam viz [docs/TODO.md](docs/TODO.md). Nejbližší kroky:
- [ ] Ověřit kalibraci trimru OUT ADJ na ACE PWM010 (přesných 10,0V při 100 %)
- [ ] Spustit PID autotuning po stabilizaci systému

## Verze firmware

| Verze | Datum | Změny |
|---|---|---|
| 1.0 | 2025-07 | Základní struktura, Modbus TCP |
| 2.0 | 2025-07 | HA entity, GPIO13, LEDC |
| 3.0 | 2025-07-12 | Logování, verzování, zobrazení verze na webu |
| 3.1–3.2 | 2025-08 | Ladění GP8101S → přechod na ACE PWM010, opraveno NPN-OC zapojení |
| 3.3 | 2026-08-04 | Stavová LED (GPIO14), oprava zobrazení verze, `substitutions` |

Podrobnosti a poučení z ladění: [docs/CHANGELOG.md](docs/CHANGELOG.md)
