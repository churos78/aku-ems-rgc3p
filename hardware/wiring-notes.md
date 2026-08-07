# Poznámky k zapojení – Aku EMS RGC3P

## Aktuální zapojení: ACE PWM010 (NPN-OC)

DIN module SB má NPN open-collector výstupy s interním pull-up 10kΩ na 24V. ACE PWM010 akceptuje NPN-OC nebo PNP vstup na svém PWM vstupu – **typ zapojení určuje, na kterou svorku patří signál**:

- **NPN-OC** (náš případ): signál na **PWM–**, **PWM+** má pevných 24V
- PNP: signál na PWM+, PWM– je GND

### Svorkovnice PWM010 (zleva doprava)

![ace](hardware/ACE.jpg)

```
[+OUT] [-OUT] [-24V] [+24V] [+PWM] [-PWM]
```

### Zapojení

| Svorka | Vodič / zdroj | Poznámka |
|---|---|---|
| +OUT | → RGC3P A4 | 0–10V výstup |
| –OUT | → RGC3P A1 | GND reference |
| –24V | Společný GND (Meanwell) | |
| +24V | Meanwell 24V, přes pin 5 RJ45 (bílo-modrá) | |
| +PWM | propojka na sousední +24V svorku | NPN-OC vyžaduje pevných 24V, ne spínaný signál |
| –PWM | pin 4 RJ45 (modrá, GPIO13) | open-collector signál – spíná na GND |

### Trimr OUT ADJ

Modul má miniaturní kalibrační trimr (šroubek, ne jumper) pro doladění přesné hodnoty výstupního napětí. Ověřit multimetrem při POWER OUT = 1.0 (mělo by být přesně 10,0V) a doladit trimrem dle potřeby.

### LEDC frekvence

2000 Hz – v rozsahu doporučeném výrobcem PWM010 (50 Hz – 2 kHz).

### Jak jsme se k tomuto zapojení dostali

Prvotní zapojení mělo signál (modrý vodič, GPIO13) na svorce PWM+ a nic na +24V – modul částečně fungoval (IN/POWER LED svítily), ale výstup byl jen ~4V místo 10V a nelineární. Teprve po prostudování aplikační dokumentace ACE se ukázalo, že jde o NPN-OC zapojení, kde PWM+ musí mít pevných 24V a signál patří na PWM–. Po prohození vodičů a propojení PWM+ s +24V svorkou modul začal dávat plných 0–10V lineárně. Následně bylo nutné odstranit softwarovou `inverted: true` z LEDC výstupu, protože správné hardwarové NPN-OC zapojení už logiku obrací samo – ponechaná softwarová inverze dělala z toho dvojitou (tedy opět špatnou) inverzi.

## Společná GND

GND Meanwellu, GND ACE PWM010 a GND reference RGC3P (A1) musí být spojeny. Ověřit multimetrem – odpor mezi všemi GND body < 1Ω.

## Napájení komponent

| Komponenta | Zdroj | Napětí |
|---|---|---|
| DIN module SB (ESP32) | Meanwell | 24V DC |
| RGC3P Us+ | Meanwell | 24V DC |
| ACE PWM010 (+24V a +PWM) | Meanwell, přes RJ45 pin 5 (bílo-modrá) | 24V DC |
| ACE PWM010 (–24V) | Společný GND | 0V |

## Poznámky k instalaci

- GPIO12 je fyzicky vadný na této desce, pravděpodobně pokusy, neřešil jsem blíže –>  GPIO13 funkční, ověřeno přímým měřením napětí na RJ45 při různých úrovních PWM
- Multimetr na PWM signálu ukazuje **průměrné** napětí, ne špičkové – při 50% duty cycle a 5V logice ukáže ~2,5V i když signál reálně přepíná mezi 0V a 5V. Důležité pamatovat při diagnostice PWM obvodů.
- Meanwell 24V/0,63A je na hraně kapacity – při rozšíření systému vyměnit za HDR-30-24 (1,25A)
- Pin 5 (bílo-modrá) tvoří točený pár s pinem 4 (modrá = SSR signál) – lepší odolnost proti rušení než nesouvisející pár
