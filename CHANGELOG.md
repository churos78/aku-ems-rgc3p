# Changelog – Aku EMS RGC3P

Od verze 3.3 existuje firmware jako jediný soubor `firmware/rgc3p-ems.yaml` – historie verzí se sleduje zde a v git logu, ne přes samostatné `version-N.yaml` soubory.

## v3.3 (2026-08-04)
- Vrácena stavová LED na GPIO14 (pin 2 RJ45) – samostatná 1Hz PWM, nezávislá na 2kHz výkonovém PWM (které je pro oko neviditelné)
- Opravena chyba „NA" u senzoru Verze firmware (chybělo `text_sensor.template.publish` – `update_interval: never` bez publikace nikdy nenastaví hodnotu)
- Číslo verze nyní centrálně v `substitutions: fw_version` – edituje se na jednom místě, propaguje se do `project.version`, log zprávy i webového senzoru

## v3.2 (2025-08)
- GP8101S definitivně vyřazen z projektu (druhý modul poškozen)
- Nahrazen ACE Automation PWM010 (PWM → 0–10V převodník, DIN lišta)
- LEDC frekvence upravena na 2000 Hz (doporučeno výrobcem PWM010, rozsah 50 Hz–2 kHz)
- Identifikováno a opraveno NPN-OC zapojení: **PWM– = signál** (GPIO13 open-collector), **PWM+ = pevných 24V** (propojeno s +24V svorkou modulu)
- Odstraněna softwarová inverze (`inverted: true`) z LEDC výstupu – správné NPN-OC zapojení řeší logiku hardwarově, dvojitá inverze dávala opačný výsledek

## v3.1 (2025-08)
- Pokusy o ladění LEDC frekvence pro GP8101S (1kHz, 100Hz) – bez úspěchu, viz sekce GP8101S níže

## v3.0 (2025-07-12)
- Přidáno logování stavu každé 2s do web log okna
- Přidáno verzování přes `esphome.project`
- Přidán sensor „Verze firmware" viditelný na webu
- Logování PID výstupu, SOC změn, switchů, startu
- Dočasně odstraněna LED5/GPIO14 jako zdánlivě redundantní vůči LED4 – ukázalo se chybným předpokladem po přechodu na vysokofrekvenční PWM (viz v3.3)

## v2.0 (2025-07-12)
- Přepracování na čtení HA entit (sfstar/hass-victron) místo přímého Modbus TCP
- GPIO13 přemapován jako SSR výstup – GPIO12 potvrzen jako fyzicky vadný testem (přímé měření napětí na RJ45 při různých úrovních PWM), GPIO13 funkční
- LEDC 1kHz místo slow_pwm (tehdejší cíl: kompatibilita s GP8101S DAC)
- Odstraněna stykač1/stykač2 logika (RGC3P řídí 3 fáze analogově, stykače nepotřeba)
- Odstraněn Modbus TCP external component

## v1.0 (2025-07-12)
- Základní struktura dle ok1hra/eth-din-dev-kit
- Modbus TCP přímé čtení Cerbo GX z ESP32
- slow_pwm výstup
- PID termostat
- SOC lineární regulace
- 3 časová okna pro termostat

---

## Historie: GP8101S (vyřazeno z projektu)

Projekt původně počítal s DFRobot GP8101S (DFR1036) jako PWM→0-10V převodníkem. Po opakovaných problémech byl nahrazen ACE PWM010. Klíčová zjištění, ponechána pro budoucí referenci:

1. **První modul** – při zpětné analýze pravděpodobně poškozen hroty multimetru při testovacím měření přímo na DPS (modul byl před měřením prokazatelně funkční, takže odpor 2k7 zapájený na DPS zkrat nezpůsobil, jak se předpokládalo původně).
2. **Druhý modul** – při zapojení s odporem 2k7 zapájeným přímo na DPS došlo při zasunutí konektoru k viditelnému jiskření → vadné zapojení, modul vykazoval interní zkrat mezi VOUT+ a GND.
3. **Napěťová specifikace** – GP8101S VCC vyžaduje 3,3–5V, ne 24V. Přímé napájení z RJ45 24V (jak bylo zapojeno) bylo mimo specifikaci a pravděpodobně přispělo k degradaci modulu.
4. **PWM hrany** – open-collector výstup DIN module SB s interním pull-up 10kΩ nedává dostatečně strmé hrany pro spolehlivou detekci PWM u GP8101S (RC zkreslení náběžné hrany přes pull-up odpor); multimetr navíc na PWM signálu ukazuje průměrné napětí, ne špičkové, což vedlo k mylné interpretaci naměřených hodnot během ladění.

**Poučení:** pro PWM→0-10V převod s open-collector (NPN-OC) výstupem je vhodnější průmyslový modul navržený přímo pro NPN-OC/PNP PWM vstup (jako ACE PWM010), ne DAC modul primárně určený pro I²C nebo přímé logické PWM (0–3,3V/5V, push-pull).
