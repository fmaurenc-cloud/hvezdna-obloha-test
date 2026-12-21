# Projektový deník – předání vývoje

## Předání práce ChatGPT – 21. 12. 2026

Toto je datovaný záznam pro další vývoj (Claude/Codex/ChatGPT), nikoli pokyn k nasazení či návratu na starší SHA. Před novou prací ověř aktuální HEAD, produkční větev a nasazenou verzi. Nepřepisuj existující dokumentaci, kód, data, uživatelské funkce ani souběžnou práci. Starou větev neslučuj bez porovnání a souhlasu. Uvedené commity a porovnání jsou stav z 21. 12. 2026; novější práce má přednost. Nasazení, migrace a vydání aplikace vyžadují zvláštní souhlas. Tento zápis je pouze dokumentace; během předání nebyl spuštěn deploy ani testy aplikace.

### Hvězdná obloha – důležité upřesnění (21. 12. 2026)
TENTO repozitář je jen export webového testu, NE zdroj nativní aplikace. Main je podle GitHubu 616fdfcd64e176bec423101faec1d668825ba413 (web v20). v19 294802fc81c9, v18 d4c8f35f92b9. Nevracet se ke starému exportu, neupravovat minifikované JS jako zdrojovou aplikaci.

Podle výslovného aktuálního upřesnění od vývojového asistenta Franka je zdroj na GitHubu v repozitáři **hvezdna-obloha**, nikoli hvezdna-obloha-test. Aktuální nativní build je **32 v Interním testování**. Obsahuje v20, opravy senzorů a dotyků od ChatGPT, plynulejší vykreslování a Mléčnou dráhu, kterou lze zapnout ve Vrstvách. Dřívější informace o buildu 8 a chybějící Mléčné dráze je historická a nesmí být použita jako současný stav. Přímý přístup ke zdrojovému repozitáři skončil 404 na připojeném GitHub účtu; číslo buildu a opravy jsou tedy převzaty z novějšího potvrzení uživatele, nikoli nově nezávisle ověřené.

Otevřený bod před obchodem: reálný test pohybu oblohy s telefonem, tlačítek, dotyků, výběru objektu, Mléčné dráhy, Fold ve složeném a rozloženém režimu. **Neopravuj již opravené senzory ani vrstvy znovu bez konkrétní reprodukce na buildu 32.** V případě úspěšného testu pokračovat přípravou vydání; bez souhlasu nic nevydávat. Do zdrojového repo doplnit záznam až po získání přístupu. Zachovat funkce, identifikátor cz.hvezdnaobloha.app, CS/EN/DE, audio, filtry, hledání, zdrojový dataset, fotografie a AI.
