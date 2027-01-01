# Drž tempo 🏋️

Minimalistická webová appka na jedinou věc: **dokopat se pravidelně do gymu.**

Žádné počítání kalorií, žádné výkonnostní tabulky. Jediná otázka zní: *dokopal ses tam?*
Když ano, orazítkuješ si den v kalendáři a držíš tempo.

![Drž tempo – screenshot](docs/screenshot.png)

## Co umí

- 📅 **Kalendář docházky** — kliknutím orazítkuješ den, kdy ses ukázal, a otevře se okno dne: pocit z tréninku a nepovinný zápis do deníku. Další kliknutí okno znovu otevře, i kvůli odebrání razítka. Tréninkové dny jsou zvýrazněné, návštěva mimo plán se počítá jako bonus (+). Mezi měsíci přejdeš šipkami nebo tahem prstu do strany.
- ⚙️ **Nastavitelné tréninkové dny** — v nastavení (kolečko vpravo nahoře) si vybereš, které dny v týdnu cvičíš — klidně dva, klidně pět. Kalendář, streak i plány se přizpůsobí. Výchozí: Út · Čt · Ne. **Změna platí od dneška** — appka si pamatuje historii rozvrhu a minulost hodnotí podle rozvrhu platného v daný den, takže změna dnů nikdy nerozbije nastřádaný streak.
- 🔥 **Tempo (streak)** — počítá tréninky v řadě podle plánovaných dnů.
- 🎟️ **Propustky (streak freeze)** — za každých 10 tréninků získáš propustku (max 3, lístky vedle nastavení). Když vynecháš tréninkový den, propustka se po návratu k tréninku uplatní automaticky a tempo se nezlomí; krytý den má v kalendáři čárkovaný rámeček s lístkem. Když je výpadek delší, než na kolik propustky stačí, streak poctivě spadne — ale propustky zůstanou na příště. Dodatečné razítko na krytý den propustku vrátí.
- 🏖️ **Pauza na dovolenou nebo nemoc** — v nastavení zadáš od–do, klidně i zpětně. Dny v pauze tempo nelámou a neberou propustky; spálené propustky se za ně vrátí. Když v pauze přesto přijdeš, trénink se počítá.
- 🧩 **Widgety** — karty pod kalendářem si v nastavení zapneš, skryješ a seřadíš; na ploše stačí widget podržet. Na výběr: Tento týden, Choreografie, Cíl, Pocity z tréninků, Deník, Celý rok (všechny měsíce s razítky na jedné obrazovce) a Další milník. Skrytím se nic nesmaže.
- 🎯 **Cesta k 10 shybům** — jednou za dva týdny zapíšeš, kolik čistých dáš v kuse, a karta ukáže křivku a kolik zbývá. Název i číslo cíle jdou změnit, takže poslouží i na něco jiného.
- 🙂 **Pocity z tréninků** — po orazítkování dne se appka zeptá, jaký byl trénink, na posuvníku od Fakt na prd přes Normálka po Fantastický. Když na posuvník nesáhneš, nic se neuloží. Zpětně se pocit mění ťuknutím na orazítkovaný den. Widget ukazuje graf, 12 tréninků najednou, šipkou se vrátíš ke starším.
- 📝 **Choreografie pro každý den zvlášť** — každý tréninkový den má vlastní plán (Den A, Den B, …). Cviky přepíšeš, přeskládáš, doplníš — a když chceš všude stejný plán, jedním tlačítkem ho zkopíruješ do všech dnů. Karta je po spuštění sbalená, rozbalíš ji ťuknutím; úpravy jsou pod seznamem cviků. Plán vypnutého dne se neztrácí; po opětovném zapnutí dne se vrátí.
- 📋 **Hotové plány** — v režimu úprav si jedním ťuknutím nahraješ šablonu do všech tréninkových dnů: „Cesta k 10 shybům“ (síla / objem / technika, u každého cviku návod, pauza a kdy přidat), „Full body 3 dny“ (12týdenní program) nebo původní okruh.
- 🔎 **Našeptávač cviků** — při psaní názvu cviku se přímo ve stránce otevře nabídka ~40 nejběžnějších cviků (dřepy, mrtvé tahy, přítahy, tlaky, core…), hledá i bez diakritiky; vybraný cvik rovnou předvyplní série × opakování a poznámku k technice.
- 📓 **Deník poznámek** — ke každému dni si uložíš postřeh z tréninku (váhy, pocity, co šlo a co ne). Píše se ve stejném okně jako pocit; u dne bez razítka ho otevřeš dlouhým podržením (na počítači i pravým tlačítkem), dál tlačítkem „+ Dnešek“ v sekci Deník, nebo ťuknutím na starší záznam v Deníku. Deník je po spuštění sbalený; po rozbalení ukáže poslední tři poznámky a tlačítkem i všechny ostatní. Dny s poznámkou mají v kalendáři tečku.
- 🎨 **4 barevná témata, každé tmavé i světlé** — Borovice, Kobalt, Švestka a Grafit. Režim jde nastavit napevno, nebo nechat podle telefonu. Hlavní barvu má karta s tempem, razítka a tlačítka, akcent grafy (shyby a pocity) a v tmavých verzích propustky.
- 💾 **Záloha a obnova** — data žijí jen v prohlížeči (localStorage), jedním klikem je vyexportuješ do JSON souboru a kdykoli zase nahraješ (třeba na novém telefonu). Když je záloha starší než 30 dní, appka ji nenápadně připomene.
- 📴 **Funguje offline** — po první návštěvě se appka uloží do cache (service worker) a jede i bez internetu.
- 📱 **Dá se nainstalovat** — na telefonu přes „Přidat na plochu“ se chová jako nativní appka.

## Jak to rozjet

Appka je čistě statická — žádný build, žádné závislosti.

**GitHub Pages (doporučeno):**
1. V repozitáři otevři **Settings → Pages**.
2. V sekci *Build and deployment* zvol **Deploy from a branch**, vyber hlavní větev a složku `/ (root)`.
3. Za chvíli appka poběží na `https://kuba-david.github.io/DrzTempo/`.
4. Na telefonu ji otevři v prohlížeči a dej **Přidat na plochu** — od té chvíle funguje i offline.

**Lokálně:** stačí otevřít `index.html` v prohlížeči. (Bez serveru nefunguje jen offline cache — na samotnou appku to nemá vliv.)

## Kde jsou moje data

Všechno (razítka, cviky, téma) se ukládá **jen lokálně v prohlížeči**. Nikam se nic neposílá.
Proto se hodí občas kliknout na **„zálohovat data“** dole na stránce — a při výměně telefonu zálohu nahrát přes **„obnovit zálohu“**.

## Struktura

| Soubor | K čemu je |
|---|---|
| `index.html` | celá appka (HTML + CSS + JS v jednom) |
| `manifest.webmanifest` | manifest pro instalaci na plochu |
| `sw.js` | service worker pro offline režim |
| `icons/` | ikony appky |
| `fonts/` | písmo Mona Sans (licence SIL OFL) |
