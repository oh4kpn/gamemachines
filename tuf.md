# Kokoonpano ja optimointi – TUF-RTX3080-O10G-GAMING & Ryzen 7 3700X

**Päivitetty:** 2026-11-29  
**Käyttäjä / verrokkitili:** `oh4kpn`  
**Testaustapa:** Paikallinen näyttö (ei RDP-etäyhteyttä)

---

## 1. Laitteisto ja ympäristö

- **Kotelo:** Fractal Define Design XL
- **Virtalähde:** TUF-GAMING-1000G
- **Emolevy:** TUF-GAMING-B550-PLUS
- **Näytönohjain:** ASUS TUF Gaming GeForce RTX 3080 OC (`TUF-RTX3080-O10G-GAMING`, ajuri `32.0.16.2140`, muistibudjetti ~9,74 Gt / 10 053 MiB)
- **Prosessori:** AMD Ryzen 7 3700X (8-Core)
- **Prosessorijäähdytin:** Noctua NH-D15
- **Keskusmuisti:** 2 × 16 GB DDR4-3600 (paikat A2 ja B2, CL26, FCLK 1800 MHz coupled)
- **Tallennus:** Samsung 970 EVO Plus
- **Käyttöjärjestelmä:** Windows 11 Pro
- **Näyttö:** Samsung Odyssey 49" (testit ajettu paikallisella näytöllä; Speed Way -ajon lokissa renderöinti `2560 × 1440` kokoruudussa, `vsync: false`)

---

## 2. Nykyiset vakaat ja hiljaiset asetukset

### Prosessori (AMD Ryzen Master – Profile 1)
- **PBO-rajat:** `PPT 120 W` / `TDC 90 A` / `EDC 110 A` (tallennettu `Profile 1` -profiiliin)
- **Jännitteet:** Automatiikalla / koskemattomina (ei manuaalisia jännitemuutoksia)
- **Muisti / Infinity Fabric:** DDR4-3600, FCLK 1800 MHz (coupled)
- **Huomio:** `4 400 MHz` on profiilin ilmoitettu maksimikatto; todelliset kellot skaalautuvat kuorman ja tehorajojen mukaan.

### Näytönohjain (GPU Tweak III – USER MODE 4)
- **Profiili:** `USER MODE 4`
- **Boost clock:** `+164` / `1949 MHz`
- **Muistit:** `19002 MHz`
- **Power target:** `110 %`
- **Voltage:** `+3 %`

### Jäähdytys ja tuuletinkäyrä (ASUS UEFI BIOS – Q-Fan Control)
- **Tila:** Manuaalisesti loivennettu / hiljaisemmaksi säädetty käyrä (korvaa oletuksen `Standard`-käyrän, joka nosti kierrokset turhan aikaisin)
- **Tavoite:** Rauhallinen äänitaso ja hallitut lämpötilat ilman tarpeetonta tuuletinryntäilyä

---

## 3. Benchmark-tulokset ja vertailu

### 3DMark Time Spy
| Ajo / Profiili | Time Spy Score | Graphics Score | CPU Score | Huomiot |
| :--- | :---: | :---: | :---: | :--- |
| **Aiempi verrokkihuippu (`oh4kpn`)** | **16 664** | **18 943** | **9 909** | Listan Top 5 % -viite (CPU clock 4 399 MHz, GPU core 2 130 MHz, mem 1 366 MHz) |
| **Session paras kokonaistulos** | **16 611** | 18 837 | **9 951** | Erittäin korkea CPU- ja kokonaistulos maltillisella teholla |
| **Varmistusajo (`120 / 90 / 110` + uusi tuuletinkäyrä)** | **16 561** | **18 859** | 9 798 | Paikallinen ajo klo 17:53; **uusi session paras Graphics-tulos (18 859)** ja tasainen käyrä |
| **Aiempi `120 / 90 / 110` -ajo** | **16 561** | 18 846 | 9 817 | Paikallinen ajo klo 17:27; lepolämpö ajon jälkeen 50,79 °C |
| **Kokeilu `125 / 90 / 110`** | **16 500** | **18 855** | 9 663 | Rasituksessa 67,44 °C, Peak Speed 4 067 MHz; CPU-piste jäi alemmas kuin `120 W` -tasolla |
| **Aiempi kokeilu `125 / 92 / 115`** | **16 474** | 18 813 | 9 667 | Ei lisähyötyä verrattuna `120 W` -profiiliin |
| **Aiempi kokeilu `130 / 95 / 120`** | **16 574** | 18 798 | 9 224 | Korkeampi lämpö- ja tuuletinkuorma, heikompi CPU-tulos |

### 3DMark Speed Way
| Ajo / Profiili | Speed Way Score | Keskiarvo FPS | Huomiot |
| :--- | :---: | :---: | :--- |
| **Ajo 2026-11-29 (5 000 pisteen rajapyykki)** | **5 000,0** | **50,01 FPS** (`50.008625 fps`) | Ajettu klo 10:13–10:14 (`SpeedWayP`); lokin 2 999 näytteen keskiarvo `50,19 FPS`, mediaani `50,23 FPS`, P1 `45,05 FPS`, P0.1 `37,56 FPS`, min `36,44 FPS`, max `125,00 FPS` |
| **Aiempi verrokki** | **4 924** | — | 20 kierroksen burn-in **98,9 %** |
| **Paikallinen ajo (`120 / 90 / 110` + `USER MODE 4` + uusi tuuletinkäyrä)** | **4 921** | **49,21 FPS** | Ajettu klo 18:00; ero aiempaan vain -3 pistettä (-0,06 %), selvästi yli raudan keskiarvon (4 667), GPU ~40–50 °C ja CPU ~40–50 °C |

---

## 4. Keskeiset havainnot ja johtopäätökset

- **5 000 pisteen rajan ylitys / saavutus:** 29.11.2026 Speed Way -ajossa saavutettiin `5 000,0` pistettä (`50,01 FPS` ensisijaisena tuloksena ja `50,19 FPS` lokin aikasarjan keskiarvona), mikä paransi aiempaa `4 921` pisteen paikallista ajoa `+79` pisteellä (`+1,61 %`).
- **Aikasarjan luonne Speed Wayssa:** Alun ensimmäisten sekuntien käynnistyspiikkien jälkeen FPS asettuu tasaisesti noin 45–56 FPS:n tuntumaan (`P1 45,05 FPS`), ja loppupuolella (~45 s eteenpäin) nähdään loiva lasku kohti ~47–48 FPS:n tasoa.
- **Paras tasapaino:** `PPT 120 / TDC 90 / EDC 110` yhdistettynä `USER MODE 4` -GPU-profiiliin ja manuaalisesti säädettyyn Q-Fan-käyrään tarjoaa parhaan suhteen suorituskyvyn, lämpöjen ja äänitason välillä.
- **PPT 125 W ja 130 W vs. 120 W:** Tehorajojen nosto `125 W` tai `130 W` tasolle ei parantanut CPU- tai kokonaistulosta yhtä hyvin kuin `120 W`, vaan lisäsi lämpö- ja äänikuormaa.
- **Speed Way -vakaus:** Hiljaisemmaksi viilattu tuuletinkäyrä ja `120 W` PBO-profiili pitävät näytönohjaimen ja prosessorin viileänä ja vakaana myös raskaassa rasituksessa.
- **Paikallinen mittaus:** Testit kannattaa ajaa paikallisella näytöllä ilman RDP-yhteyttä luotettavien tulosten varmistamiseksi.
