# 📊 Metody měření konverzí: OCI vs. EC vs. ECL

Tento přehled slouží k pochopení rozdílů mezi technologiemi pro sledování konverzí. Výběr správné metody závisí na tom, zda probíhá prodej přímo na webu, nebo se finalizuje v CRM (obchodníkem).

---

## 1. Klasické OCI (Offline Conversion Import)
*„Stará škola“ postavená na ID kliku.*

* **Logika:** Stojí a padá na **GCLID** (Google Click ID). Uživatel klikne na reklamu -> GCLID se propíše do URL -> zachytíme ho a uložíme k leadu v CRM. Při uzavření obchodu pošleme Googlu zpět: `GCLID + název konverze + čas + hodnota`.
* **Technologie:** Skripty na webu (skrytá pole formuláře), úprava CRM databáze a upload (manuální, SFTP nebo API).
* **✅ Výhody:** 100% jistota párování konkrétního kliku a konverze.
* **❌ Nevýhody:** GCLID nepřežije cross-device cestu, blokování cookies (ITP u Safari) nebo telefonické objednávky.

---

## 2. Enhanced Conversions (EC) – "Pro web/e-shopy"
*Doplňková vrstva pro zpřesnění online měření.*

* **Logika:** Slouží k vylepšení přesnosti konverzí přímo na webu (např. nákup). Google využije e-mail uživatele, který zahashuje a spáruje se svou databází přihlášených uživatelů.
* **Technologie:** **GTM** nebo **gtag**, který při konverzi „vyluxuje“ e-mail z pole nebo datové vrstvy (datalayer), provede **SHA-256 hash** a pošle ho s tagem.
* **✅ Výhody:** Pomáhá modelování v prostředí bez cookies a u nákupů napříč zařízeními.
* **❌ Nevýhody:** Neřeší nic, co se děje „mimo web“ (v CRM systému).

---

## 3. Enhanced Conversions for Leads (ECL) – "Hybrid"
*OCI na steroidech, které nepotřebuje GCLID.*

* **Logika:** Jako propojovací klíč používá **e-mail nebo telefon**. Na webu zachytíte e-mail (zahashovaný) a pošlete ho Googlu. Později v CRM vezmete ten samý e-mail a pošlete informaci o konverzi zpět. Google si je spáruje na svém backendu.
* **Technologie:** Kombinace GTM (zachycení na webu) a **Google Ads Data Manager** nebo API (nahrání ze CRM).
* **✅ Výhody:** Obrovská odolnost (durabilita). Funguje bez GCLID, přežije promazání cookies a je nejlepší pro cross-device. Průměrně o **10 % více konverzí** než běžné OCI.
* **❌ Nevýhody:** Náročnější implementace a nutnost hlídat kvalitu hashování (SHA-256).

---

### 💡 Srovnávací tabulka

| Funkce | OCI (Klasik) | Enhanced Conv. (Web) | EC for Leads (ECL) |
| :--- | :--- | :--- | :--- |
| **Identifikátor** | GCLID | Zahashovaný e-mail/tel | Zahashovaný e-mail/tel |
| **Místo konverze** | Offline (CRM) | Online (Web) | Offline (CRM) |
| **Potřeba GCLID** | Ano (kritické) | Ne | Ne (volitelné) |
| **Cross-device** | Slabé | Silné | **Velmi silné** |
| **Hlavní benefit** | Přímá atribuce kliku | Přesnost online měření | Kvalita leadů bez cookies |

> **Tip pro klienty:** Pokud váš obchodní proces končí podpisem smlouvy mimo web, je **ECL** aktuálně nejvyspělejší cesta k přesným datům v Google Ads.