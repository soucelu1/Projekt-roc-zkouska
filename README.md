# Projekt-roc-zkouska
Ročníkový projekt
# Údržba PC: Vyčištění kompresorem a přepastování CPU

## 1. Cíl projektu
Vyčistit stolní PC od prachu, vyměnit teplovodivou pastu na procesoru, ověřit vliv na provozní teploty a zdokumentovat celý postup včetně problémů a vylepšení.

## 2. Současný stav (před zásahem)
- **Hardware:** CPU: 11th Gen Intel(R) Core(TM) i5-11400F @ 2.60GHz, chladič, GPU: NVIDIA GeForce GTX1660 Super , skříň: Acer Aspire TC-1660 , zdroj, pasta: ARCTIC MX-4 THERMAL COMPOUND
- **Výchozí měření:** Teplota vklidu je 50°C, Pro vytvoření zátěže jsem použil aplikaci Cinebench (dostupná na microsoft store)
- **Fotodokumentace / schémata:** [odkazy na obrázky a schéma airflow/zapojení]

## 3. Průběh prací a řešení problémů a vize do budoucna
- Mám po ruce: kompresor, šroubovák, novou pastu a papírový kapesník nebo utěrku, která nepouští vlákna.

**Příprava**

1. Nechám PC 5-10 minut běžet, aby pasta změkla.

2. Vypnu ho i zdroj, vytáhnu všechny kabely a podržím 5 sekund tlačítko zapnutí.

3. Sundám bočnici a dotknu se kovu skříně, abych ze sebe vybil statickou elektřinu.

**Čištění prachu**

1. PC budu čistit na balkoně a foukám krátkými dávkami ze vzdálenosti aspoň 15-20 cm.

2. Ventilátory si přidržím prstem, aby se neroztočily.

3. Postupně profouknu filtry, ventilátory, chladič procesoru, grafiku, desku a zdroj (jen přes mřížky, neotvírám ho).

**Výměna pasty**

1. Odpojím kabel ventilátoru chladiče.
   
2. Odmontuji šrouby (ideálně do kříže) a sundám chladič.

3. Chladičem jemně zakroutím a zvednu ho. Netahám silou.

4. Setřu starou pastu z procesoru i ze spodku chladiče. Procesor nevytahuji a páčku patice neotvírám.

5. Doprostřed procesoru dám kapku pasty velikosti hrášku a neroztírám ji.

6. Nasadím chladič zpět položím ho rovně a utahuji šrouby postupně do kříže.

7. Zapojím ventilátor zpět do konektoru CPU_FAN.

**Kontrola**

1. Zapojím a zapnu PC, zkontroluji, že se točí ventilátory, a v BIOSu se podívám na teplotu. V klidu bývá zhruba 30-50 °C.
  
2. Kdyby rychle rostla k 80-90 °C, PC vypnu a zkontroluji usazení chladiče.
   

Žádný problém při práci nenastal a práce mi trvala zhruba 30 minut.

Do budoucna plánuji upgrade jak CPU tak GPU počítač už mám 4 roky a myslím si že už je na čase jít o level výš

## 4. Výsledky a porovnání (před vs. po)
| Stav | Teplota CPU (klid) | Teplota CPU (zátěž) | Poznámka |
| :--- | :---: | :---: | :--- |
| Před údržbou | 50 °C | 78 °C | Počítač je hodně hlučný ale na to že jsem ho asi půl roku nečistil si myslím že to je dobrý výsledek |
| Po údržbě |40 °C | 75 °C | Počítač již není tak hlučný a teplota CPU se hlavně při klidovém stavu zlepšila |

## 5. Poděkování
Chtěl bych poděkovat především Filipovi Felklovi za vypůjčení pasty. Dále bych chtěl poděkovat panu Vinterovi za to že mě konečně donutil si PC vyčistit.

## 6. Citace použitých zdrojů
ANTHROPIC. Claude [online]. [verze 5.5 Sonnet]. 2024–2026 [cit. 2026-12-17]. Dostupné z: https://claude.ai/

ARCTIC. MX-4: Premium Performance Thermal Paste [online]. © 2026 [cit. 2026-12-17]. Dostupné z: https://www.arctic.de/en/MX-4/ACTCP00002B

GOOGLE. Gemini [online]. [4 Hydrogen]. 2024–2026 [cit. 2026-12-17]. Dostupné z: https://gemini.google.com/

INTEL CORPORATION. Intel® Core™ i5-11400F Processor (12M Cache, up to 4.40 GHz) - Product Specifications [online]. © 2021–2026 [cit. 2026-12-17]. Dostupné z: https://ark.intel.com/content/www/us/en/ark/products/212271/intel-core-i511400f-processor-12m-cache-up-to-4-40-ghz.html

MAXON COMPUTER. Cinebench [software]. Verze [2026]. [cit. 2026-12-17]. Dostupné z: https://www.maxon.net/en/cinebench

REALIX. HWiNFO [software]. Verze [doplň verzi, např. 8.0]. [cit. 2026-12-17]. Dostupné z: https://www.hwinfo.com/

## 7. Doporučená literatura
INTEL CORPORATION. How to Apply Thermal Paste and How It Works. Dostupné z: https://www.intel.com/content/www/us/en/gaming/resources/how-to-apply-thermal-paste.html
TOM'S HARDWARE. How to Apply Thermal Paste to Your CPU. Dostupné z: https://www.tomshardware.com/uk/how-to/apply-thermal-paste-to-your-cpu
HORÁK, Jaroslav. Hardware: učebnice pro pokročilé. 4., aktualiz. vyd. Brno: Computer Press, 2007. 360 s. ISBN 978-80-251-1741-5.

