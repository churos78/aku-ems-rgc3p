# TODO – Aku EMS RGC3P

## Hardware

- [ ] Ověřit kalibraci trimru **OUT ADJ** na ACE PWM010 – při POWER OUT = 1.0 změřit multimetrem OUT+, mělo by být přesně 10,0V
- [ ] Fyzicky označit stavovou LED (GPIO14 / pin 2 RJ45) v rozvaděči, ať obsluha ví co sleduje

## Home Assistant

- [ ] Nahradit 4 staré automatizace bojlerů souborem `homeassistant/boilery-pri-prebytku.yaml`, ověřit, že registry ID entit fungují (jinak použít `switch.xxx`)
- [ ] Sledovat chování: pečení na L3 → limiter sníží patronu → přetok na L1/L2 → zapnutí bojlerů

## Firmware

- [ ] **Naladit limiter odběru (v4.0)** po nasazení – sledovat log (`ZÁSAH`, `STROP`), případně upravit práh (75 W), prodlevu (6 s), držení stropu (60 s). Gain zásahu 0,8 je v kódu a nemusí sedět na nelineární fázové řízení RGC3P.
- [ ] Ověřit, jak často sfstar/hass-victron obnovuje fázové senzory (cíl ≤ 5 s); při pomalém intervalu zvážit přímé Modbus TCP z ESP
- [ ] Rozhodnout, zda limiter omezuje i termostat (přepínač „Limiter omezuje i termostat“, výchozí OFF)
- [ ] **PID autotuning** – spustit po stabilizaci systému
  - Bojler studený, regulace podle teploty ON
  - HA → Developer Tools → Services → `esphome.rgc3p_ems_climate_pid_autotune`
  - Po dokončení aktualizovat kp/ki/kd v YAML → nová verze firmware
- [ ] Přidat `restore_value: true` pro SOC KEEP/THRESHOLD/SPREAD po ověření stability

## Budoucí rozšíření

- [ ] Přidat druhý teplotní senzor (výstup AKU nádrže) přes JST konektor GPIO15
- [ ] Wattrouter – regulace dle exportu/importu ze sítě (grid power entita z Victron)
- [ ] HA dashboard karta pro EMS (Lovelace)
- [ ] Notifikace při přehřátí / výpadku Cerbo GX

## Vyřešeno

- [x] GP8101S nahrazen ACE PWM010 (dva poškozené moduly, nekompatibilita s open-collector PWM hranami)
- [x] Identifikováno a opraveno NPN-OC zapojení PWM010 (PWM– = signál, PWM+ = pevných 24V)
- [x] Odstraněna nadbytečná softwarová inverze LEDC
- [x] Oprava zobrazení verze firmware na webu (bug: chybějící `publish_state`)
- [x] Stavová LED obnovena na GPIO14 se správnou 1Hz logikou
- [x] GPIO12 potvrzen jako vadný, GPIO13 jako funkční náhrada (ověřeno měřením)
