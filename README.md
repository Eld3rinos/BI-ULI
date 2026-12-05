<p align="center">
  <img src="docs/media/hero.png" alt="ULI: appka na dril zápočtového testu BI-ULI" width="100%">
</p>

<p align="center">
  <a href="https://eld3rinos.github.io/BI-ULI/"><b>Otevřít eld3rinos.github.io/BI-ULI</b></a>
  &nbsp;·&nbsp; offline &nbsp;·&nbsp; zdarma &nbsp;·&nbsp; bez registrace
</p>

**ULI** je appka na procvičení zápočtového testu **BI-ULI (Úvod do Linuxu)** na FIT ČVUT. Běží na iPhonu, Androidu
i počítači v prohlížeči na [eld3rinos.github.io/BI-ULI](https://eld3rinos.github.io/BI-ULI/). Obsahuje všech 70 otázek
z procvičovacího testu, který studenti sdílejí na fit-wiki. U každé otázky se dozvíš, proč je odpověď správná
a proč ta tvoje nebyla. Kolo má 10 otázek, takže ho stihneš cestou v metru.

Tohle je česká verze. Originál ve slovenštině napsal [teoobarca](https://github.com/teoobarca/bi-uli) a jeho první verze
vznikla z jednoho promptu v [Claude Code](https://claude.com/claude-code) a [T3 Code](https://t3.codes).

## Jak začít

| Zařízení | Co udělat |
|---|---|
| **iPhone** (iOS 18.2+) | V Safari otevři [eld3rinos.github.io/BI-ULI](https://eld3rinos.github.io/BI-ULI/), ťukni na **Sdílet** a **Přidat na plochu**. |
| **Android, počítač** | Otevři [eld3rinos.github.io/BI-ULI](https://eld3rinos.github.io/BI-ULI/) v aktuálním prohlížeči. V Chromu ji můžeš přidat na plochu. |

**iPhone: přidej si ji na plochu ještě před učením.** Appka na ploše začíná od nuly a v samotném Safari se postup po
7 dnech bez návštěvy smaže.

<table>
<tr>
<td width="300"><img src="docs/media/demo.gif" alt="Ukázka: jedno kolo v appce (slovenská verze)" width="300"></td>
<td>

### Co umí

- **Kola po 10 otázkách.** Na odpověď stačí jedno ťuknutí, možnosti máš dole pod palcem.
- **Zpětná vazba, která učí.** Dozvíš se, proč je odpověď správná, proč je tvoje volba špatná, dostaneš pomůcku
  na zapamatování a ukázku z terminálu.
- **Chyby se vracejí.** Otázka, kterou pokazíš, přijde znovu za 3 otázky. Potom za pár minut, za pár hodin a za pár dní,
  dokud ji neumíš najisto (Leitnerovy boxy).
- **Zkouška nanečisto.** 50 náhodných otázek bez nápovědy a se stopkami, výsledek v bodech jako u ostrého testu.
- **Upřímný odhad.** Domov ukáže, kolik bys měl u zkoušky a jakou máš šanci projít. Po špatné odpovědi odhad nikdy
  nestoupne.
- **Otázky zůstávají anglicky**, přesně jako v testu. Tlačítko CZ ukáže český překlad.

</td>
</tr>
</table>

## Zápočtový test v kostce

| | |
|---|---|
| Co to je | test **Final Comprehensive Exam (Modules 2-18)** v kurzu NetAcad „ULI 2026“, píše se v učebně FIT |
| Otázky | 50 otázek anglicky, náhodně ze všech kapitol |
| Body | 1,6 b za otázku, celkem 80 b |
| Na zápočet | **alespoň 64 b** (80 %), tj. nejvýše 10 chyb |
| Pokusy | 2 |
| Pomůcky | žádné, ani papír a tužka, s sebou studentský průkaz |
| Výsledek | hned po odevzdání |

Zdroje: [courses BI-ULI](https://courses.fit.cvut.cz/BI-ULI/classification/index.html) (body, pokusy, pomůcky),
kurz NetAcad „ULI 2026“ (název testu, 80 b, 2 pokusy), [fit-wiki BI-ULI](https://fit-wiki.cz/%C5%A1kola/p%C5%99edm%C4%9Bty/bi-uli)
(50 otázek).

**Klíč je ověřený.** Podle autora originálu byly odpovědi v appce ověřeny na ostrém testu (ZS 2026/27) a shodují se
na **100 %**.

**Je to právě těchto 70 otázek?** Oficiálně courses říká jen „náhodně vybrané otázky ze všech kapitol“. Studenti
na fit-wiki však od roku 2019 shodně píšou, že ostrý test je výběr 50 otázek z poolu 70 a že procvičovací test
„obsahuje vše co může být v testu“. Těch 70 otázek zároveň pokrývá všechny kapitoly. Jistotu na 100 % ti nedá nikdo,
ale všechno tomu nasvědčuje.

**Přihlas se předem.** Na netacad.com si zkontroluj, že se dostaneš do kurzu „ULI 2026“. Podle Discordu lidé
často zjistí až před testem, že nemají heslo.

## Pozor na těchto 9 otázek

Test se hodnotí podle klíče Cisco/NDG, který se místy neshoduje se skutečným Linuxem. Appka učí odpověď podle
klíče, protože za ni dostaneš body, a u těchto otázek tě na rozdíl upozorní.

| # | Klíč chce | V praxi |
|---|---|---|
| 6 | Windows nemá „Linux compatibility mode“ | Windows 10/11 mají WSL |
| 7 | Interpretované jazyky „mají více funkcí“ | Obecně to neplatí |
| 33 | `tar -tzf foo.tar.gz` | GNU tar zvládne i `tar -tf` (kompresi rozpozná sám) |
| 41 | `test $USERS -eq 5` | Při hodnotě 5 projde i `test $USERS = 5` (porovná řetězce) |
| 44 | GPT: `sgdisk`, `gdisk`, `cgdisk` | I novější `sfdisk` už umí GPT |
| 45 | `ps` ukáže jen procesy aktuálního shellu: True | Přesněji: procesy s tvým EUID na stejném terminálu |
| 51 | `service network restart` „vypne rozhraní, znovu načte konfiguraci…“ | I „zastaví a znovu spustí“ je pravda |
| 54 | Tradiční UNIX: 16 skupin | Závisí na verzi (V7 měl 1 aktivní, BSD 16) |
| 59 | `groupmod` nepřidává uživatele: False | shadow-utils 4.11+ má `groupmod -a -U` |

## Obrazovky

Snímky jsou ze slovenského originálu, česká verze vypadá stejně.

<p align="center"><img src="docs/media/screens-light.png" alt="Obrazovky appky ve světlém režimu" width="100%"></p>

<details>
<summary>Tmavý režim</summary>
<p align="center"><img src="docs/media/screens-dark.png" alt="Obrazovky appky v tmavém režimu" width="100%"></p>
</details>

## Časté otázky

**Potřebuje internet?** Jen při prvním otevření (asi 5 MB), potom jde i offline.

**Kde je můj postup?** Jen v tvém zařízení, bez účtu. Mezi zařízeními se nepřenáší.

**Jak appku aktualizuji?** Sama: novou verzi uvidíš, když ji zavřeš a znovu otevřeš.

**Na iPhonu se neotevře.** Je potřeba iOS 18.2 nebo novější. Na starším použij počítač.

**Našel jsem chybu v otázce nebo ve vysvětlení.** Založ [issue](https://github.com/Eld3rinos/BI-ULI/issues) nebo
uprav [`content/questions.json`](content/questions.json) a pošli pull request. Každá otázka je jeden objekt
s textem, možnostmi, vysvětlením a ukázkou. Český text je v polích `questionSk`, `explanation`, `hook` a `note`
(názvy polí zůstaly z originálu).

<details>
<summary><b>Pro vývojáře</b></summary>

Kotlin, Compose Multiplatform, Material 3: jeden kód pro Android i web (Kotlin/Wasm). Žádný server ani analytika.

- `content/questions.json`: 70 otázek, zdroj pravdy. `python3 content/check.py` ho zkontroluje.
- `shared/src/commonMain/kotlin/dev/hamper/uli/`: celá appka. `engine/` je učení (Leitnerovy boxy, kola,
  zkouška, odhad), pokryté unit testy.
- `app/` je obal pro Android, `shared/src/wasmJsMain/` obal pro prohlížeč.
- Postup je v `progress.json`, rozpracované kolo nebo zkouška v `session.json` (na webu v `localStorage`). Poškozená
  data se nesmažou, appka je odloží stranou.

```sh
scripts/web.sh                   # webová verze do build/web/ (stačí JDK 21+, Android SDK není potřeba)
build/tools-venv/bin/python scripts/web-check.py   # proklikne ji jako iPhone, Android a počítač (Playwright)
scripts/web-publish.sh           # zveřejní ji na GitHub Pages (větev gh-pages)
scripts/gate.sh                  # testy + debug build + překlad webu + kontrola obsahu (potřebuje Android SDK)
./gradlew :app:assembleRelease   # APK, potřebuje Android SDK a podpisový klíč v ~/.uli/android-signing.properties
```

`scripts/web.sh` si fonttools nainstaluje samo do `build/tools-venv` (nebo použije `uvx`, je-li k dispozici).
Pro `web-check.py` doinstaluj do stejného venv `playwright==1.64.0` a spusť `build/tools-venv/bin/playwright install webkit chromium`.

</details>

## Licence

Neoficiální studentský projekt, nemá nic společného s ČVUT, FIT ani Cisco. Texty otázek a odpovědí patří
Cisco Networking Academy / NDG (kurz Linux Essentials) a pocházejí z procvičovacího testu, který studenti
sdílejí na fit-wiki. Vysvětlení, překlady a kód jsou pod licencí [MIT](LICENSE) (originál © teoobarca). Fonty
Google Sans Flex a JetBrains Mono jsou pod licencí [OFL](licenses/).
