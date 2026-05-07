# Blum Next App Template

Tento projekt je připravený základ webové aplikace. Nemusíte teď rozumět všem technickým názvům. Pro začátek stačí, když podle kroků níže zvládnete nainstalovat nástroje, projekt spustit, udělat první malou změnu a uložit ji přes Git.

> Všechny příkazy v této příručce jsou psané pro Windows PowerShell.

<a id="obsah"></a>
## Obsah

- [Co vas ceka](#co-vas-ceka)
- [Co budete stavet](#co-budete-stavet)
- [1. Nainstalujte si nastroje](#1-nainstalujte-si-nastroje)
- [2. Pripravte si Visual Studio Code](#2-pripravte-si-visual-studio-code)
- [3. Ziskejte vlastni kopii projektu](#3-ziskejte-vlastni-kopii-projektu)
- [4. Spustte projekt poprve](#4-spustte-projekt-poprve)
- [5. Jak se vyznat v projektu](#5-jak-se-vyznat-v-projektu)
- [6. Udelejte prvni malou zmenu](#6-udelejte-prvni-malou-zmenu)
- [7. Git a GitHub bez stresu](#7-git-a-github-bez-stresu)
- [8. Kdyz neco nefunguje](#8-kdyz-neco-nefunguje)
- [9. Zadani praxe](#9-zadani-praxe)
- [10. Tahak pojmu a prikazu](#10-tahak-pojmu-a-prikazu)

<a id="co-vas-ceka"></a>
## Co vas ceka

V této fázi budete dělat hlavně tyto věci:

1. nainstalujete si Visual Studio Code, Git a Node.js,
2. otevřete projekt ve VS Code,
3. spustíte aplikaci v prohlížeči,
4. vytvoříte první vlastní stránku,
5. uložíte změny přes Git a GitHub.

Projekt už v sobě má připravenou stránku, serverovou část i databázi. Vy na to budete postupně navazovat.

```mermaid
flowchart LR
    A[Pripravit nastroje] --> B[Otevrit projekt]
    B --> C[Spustit aplikaci]
    C --> D[Udelat prvni zmenu]
    D --> E[Ulozit zmenu pres Git]
```

<a id="co-budete-stavet"></a>
## Co budete stavet

Během praxe budete vytvářet jednoduchou aplikaci **Bazar** v rámci Blogic Store.

Jejím cílem je, aby si spolupracovníci mezi sebou mohli nabídnout věci k prodeji nebo k přenechání zdarma. Aplikace nebude řešit samotnou platbu. Pomůže hlavně se zveřejněním nabídky a předáním kontaktu.

Na konci by vaše aplikace měla umět aspoň toto:

- zobrazit seznam nabídek,
- zobrazit detail nabídky,
- přidat novou nabídku,
- zobrazit kategorii nabídky,
- změnit stav nabídky.

Na práci máte 2 týdny. První týden je hlavně o spuštění projektu a vytvoření první funkční části. Druhý týden je o dokončení povinných bodů a případných vylepšeních.

```mermaid
timeline
  title Plan praxe na 2 tydny
  section Prvni tyden
    Den 1 : Priprava prostredi : Spusteni projektu
    Zbytek tydne : Navrh dat : Seznam nabidek : Detail nabidky
  section Druhy tyden
    Zacatek : Formular : Kategorie : Stav nabidky
    Konec : Kontrola aplikace : Vzhled : Volitelna rozsireni
```

Podrobné zadání najdete níž v sekci [9. Zadani praxe](#9-zadani-praxe).

<a id="1-nainstalujte-si-nastroje"></a>
## 1. Nainstalujte si nastroje

Budete potřebovat jen čtyři věci:

- Windows,
- PowerShell,
- Visual Studio Code,
- Git,
- Node.js a npm.

### Visual Studio Code

1. Otevřete <https://code.visualstudio.com/download>.
2. Stáhněte si Windows instalátor.
3. Spusťte instalaci.
4. Po instalaci zavřete a znovu otevřete PowerShell.

Ověření:

```powershell
code --version
```

Pokud příkaz `code` nefunguje, nevadí. VS Code můžete otevřít i přes nabídku Start nebo přes `File -> Open Folder...`.

### Git

1. Otevřete <https://git-scm.com/download/win>.
2. Stáhněte a nainstalujte Git pro Windows.
3. Ve většině případů můžete nechat výchozí nastavení instalátoru.
4. Po instalaci znovu otevřete PowerShell.

Ověření:

```powershell
git --version
```

Pak si nastavte jméno a e-mail, které se budou zapisovat k vašim commitům:

```powershell
git config --global user.name "Jan Novak"
git config --global user.email "jan.novak@example.com"
```

Tip: ideálně použijte stejný e-mail jako na GitHubu.

### Node.js a npm

1. Otevřete <https://nodejs.org/en/download>.
2. Stáhněte si Windows Installer (.msi) pro LTS verzi.
3. Dokončete instalaci.
4. Zavřete a znovu otevřete PowerShell.

Ověření:

```powershell
node -v
npm -v
```

Pokud některý příkaz není rozpoznán, nejčastěji pomůže zavřít PowerShell a otevřít ho znovu. Když to nepomůže, instalace se pravděpodobně nedokončila správně.

<a id="2-pripravte-si-visual-studio-code"></a>
## 2. Pripravte si Visual Studio Code

Jakmile máte VS Code nainstalované, udělejte toto:

1. Otevřete projektovou složku ve VS Code.
2. Otevřete integrovaný terminál přes `Terminal -> New Terminal`.
3. Zkontrolujte, že v terminálu běží PowerShell.
4. Nainstalujte doporučená rozšíření.

V projektu už je připravený seznam doporučených rozšíření v [`.vscode/extensions.json`](.vscode/extensions.json).

Nejdůležitější jsou:

- `Biome` pro kontrolu a úpravu kódu,
- `EditorConfig` pro stejné formátování u všech studentů,
- `Tailwind CSS IntelliSense` pro nápovědu ve stylech,
- `Mermaid Chart` pro zobrazení diagramů v Markdown dokumentech.

Pokud v Markdown preview neuvidíte diagramy, nejdřív zkontrolujte, že máte nainstalované rozšíření `Mermaid Chart`.

<a id="3-ziskejte-vlastni-kopii-projektu"></a>
## 3. Ziskejte vlastni kopii projektu

Budete pracovat ve svém forku. To znamená, že si na GitHubu vytvoříte vlastní kopii šablony a budete měnit právě tu.

1. Na GitHubu klikněte na `Fork`.
2. Otevřete PowerShell.
3. Naklonujte si svůj fork.

```powershell
git clone https://github.com/YOUR-USERNAME/blum-next-app-template.git
cd blum-next-app-template
```

Pokud funguje příkaz `code`, můžete projekt rovnou otevřít takto:

```powershell
code .
```

Pokud nefunguje, otevřete VS Code ručně a zvolte `File -> Open Folder...`.

Když je vše v pořádku:

- v PowerShellu jste ve složce `blum-next-app-template`,
- ve VS Code vidíte složky `src`, `messages` a `public`,
- můžete pokračovat dál ke spuštění projektu.

<a id="4-spustte-projekt-poprve"></a>
## 4. Spustte projekt poprve

V otevřeném projektu spusťte v PowerShellu tyto příkazy:

```powershell
npm install
npm run db:migrate
npm run dev
```

Pak otevřete prohlížeč na adrese `http://localhost:3000`.

Co tyto příkazy dělají:

- `npm install` stáhne knihovny, které projekt potřebuje,
- `npm run db:migrate` připraví lokální databázi,
- `npm run dev` spustí vývojový server.

```mermaid
flowchart LR
    A[Otevri PowerShell ve slozce projektu] --> B[npm install]
    B --> C[npm run db:migrate]
    C --> D[npm run dev]
    D --> E[Otevri http://localhost:3000]
```

Když všechno funguje, uvidíte první verzi aplikace.

### Jak poznate, ze jste udelali vse spravne

- v terminálu nevidíte červenou chybu, která by běh zastavila,
- v prohlížeči se otevře aplikace místo chybové stránky,
- po uložení změny v souboru se stránka často sama obnoví.

Pokud tohle nevidíte, přeskočte do sekce [8. Kdyz neco nefunguje](#8-kdyz-neco-nefunguje).

<a id="5-jak-se-vyznat-v-projektu"></a>
## 5. Jak se vyznat v projektu

Na začátek vám stačí znát jen několik složek:

```text
src/
  app/         stranky a serverove endpointy
  components/  znovupouzitelne casti obrazovky
  db/          databaze a migrace
messages/      texty aplikace
public/        obrazky a dalsi verejne soubory
```

### Kde zacit s jednoduchou zmenou

- když chcete změnit stránku, začněte ve `src/app/`,
- když chcete změnit text, hledejte nejdřív ve stránce a pak v `messages/`,
- když chcete přidat obrázek, začněte ve složce `public/`,
- když chcete udělat část obrazovky, která se má opakovat, dívejte se do `src/components/`.

### Ceho se zatim nemusite dotykat

Pokud jen spouštíte projekt a děláte první malé změny, zatím nemusíte upravovat:

- konfigurační soubory v rootu projektu,
- databázové migrace,
- části kódu, kterým zatím nerozumíte.

To není chyba. Na začátku je správně držet se jednoduchých změn.

### Tri soubory, ktere budete potkavat nejcasteji

- `page.tsx` znamená stránku,
- `layout.tsx` znamená společný obal pro více stránek,
- `route.ts` znamená serverový endpoint.

### Jedna specialni slozka

V projektu už teď uvidíte složku [`src/app/[locale]`](src/app/%5Blocale%5D). To jen znamená, že část adresy v prohlížeči se mění podle jazyka. Proto vidíte adresu jako `/cs`.

### Jak zmenit text a preklad

Některé texty najdete přímo ve stránce. Jiné texty jsou uložené zvlášť ve složce [`messages`](messages).

To pro vás znamená:

- když text najdete přímo v `page.tsx`, upravíte ho tam,
- když ho tam nenajdete, podívejte se do [`messages/cs.json`](messages/cs.json),
- `/cs` v adrese znamená českou verzi stránky,
- když přidáte nový text, je dobré myslet i na to, že může být potřeba jako překlad.

Pro začátek si stačí zapamatovat jen toto: text nemusí být vždy napsaný přímo ve stránce.

### Jak projekt funguje jako celek

V šabloně už je jedna hotová cesta od dat až po obrazovku. Nemusíte znát každý detail. Stačí si zapamatovat směr:

```mermaid
flowchart LR
    A[Databaze sqlite.db] --> B[Serverovy endpoint route.ts]
    B --> C[Hook useSystemSettings]
    C --> D[Komponenta na strance]
```

V tomto projektu ji najdete v těchto souborech:

- [`src/app/api/system-settings/route.ts`](src/app/api/system-settings/route.ts),
- [`src/hooks/useSystemSettings.ts`](src/hooks/useSystemSettings.ts),
- [`src/components/infrastructure/MaintenanceModal.tsx`](src/components/infrastructure/MaintenanceModal.tsx).

To je dobrý první příklad toho, že data nemusí být napsaná přímo ve stránce.

<a id="6-udelejte-prvni-malou-zmenu"></a>
## 6. Udelejte prvni malou zmenu

První malá změna bude vytvoření vlastní stránky.

### Krok 1: vytvorte novou slozku a soubor

Vytvořte tento soubor:

```text
src/app/[locale]/moje-prvni-stranka/page.tsx
```

### Krok 2: vlozte tento kod

```tsx
export default function MojePrvniStrankaPage() {
  return <h1>Moje prvni stranka</h1>;
}
```

### Krok 3: otevrite stranku v prohlizeci

Otevřete adresu:

```text
http://localhost:3000/cs/moje-prvni-stranka
```

Pokud stránku vidíte, udělali jste první vlastní změnu správně.

### Jak upravim existujici stranku

Když nechcete vytvářet novou stránku, můžete upravit už existující soubor [`src/app/[locale]/page.tsx`](src/app/%5Blocale%5D/page.tsx).

To je často nejrychlejší způsob, jak si něco bezpečně vyzkoušet.

Kontrolní bod:

- uložíte soubor,
- obnovíte stránku `/cs`,
- uvidíte změněný text nebo jiný obsah.

### Jak pridam cast obrazovky

Když chcete něco používat na více místech, patří to obvykle do složky [`src/components`](src/components).

Pro začátek vám stačí vědět toto:

- stránka je místo, kde skládáte obsah dohromady,
- komponenta je menší část obrazovky, kterou můžete použít znovu.

Nemusíte to hned umět napsat od nuly. Důležité je vědět, kam taková změna patří.

### Jak pridam obrazek

Obrázek patří do složky [`public`](public).

Pak ho stránka může načíst přes cestu jako:

```text
/muj-obrazek.png
```

To je dobrý začátek, když chcete do projektu přidat logo, fotku nebo ikonku.

### Volitelne na pozdeji

Nemusíte to dělat hned teď, ale brzo se vám budou hodit i tyto tři vzory.

#### Priklad layoutu

```text
src/app/[locale]/dashboard/layout.tsx
```

```tsx
import type { PropsWithChildren } from "react";

export default function DashboardLayout({ children }: PropsWithChildren) {
  return <section>{children}</section>;
}
```

#### Priklad endpointu

```text
src/app/api/ping/route.ts
```

```ts
export function GET() {
  return Response.json({ message: "pong" });
}
```

#### Priklad dynamicke adresy s ID

```text
src/app/[locale]/items/[id]/page.tsx
```

```tsx
export default async function ItemPage(props: PageProps<"/[locale]/items/[id]">) {
  const { id } = await props.params;

  return <h1>Polozka {id}</h1>;
}
```

To znamená, že stejný soubor může obsloužit například `/cs/items/1` i `/cs/items/25`.

<a id="7-git-a-github-bez-stresu"></a>
## 7. Git a GitHub bez stresu

Po každé větší změně je dobré ji uložit do vlastní větve.

```mermaid
flowchart LR
    A[Fork na GitHubu] --> B[git clone]
    B --> C[git checkout -b moje-zmena]
    C --> D[Upravit soubory]
    D --> E[git add .]
    E --> F[git commit]
    F --> G[git push -u origin moje-zmena]
    G --> H[Pull request na GitHubu]
```

Praktický příklad:

```powershell
git checkout -b moje-prvni-zmena
git add .
git commit -m "Add first page"
git push -u origin moje-prvni-zmena
```

Pak na GitHubu otevřete pull request ze své větve do `main` ve svém forku.

### Jak poznate, ze se zmena ulozila na GitHub

- po `git push` nevidíte červenou chybu,
- na GitHubu vidíte svou větev nebo nový commit,
- v pull requestu vidíte změny, které jste udělali.

### Co obvykle odevzdavate

Na konci praxe obvykle odevzdáte:

- odkaz na váš fork nebo pull request,
- krátký popis toho, co aplikace umí,
- informaci, které povinné části máte hotové,
- případně seznam volitelných rozšíření, která jste stihli.

Nejdůležitější je odevzdat to, co je už nahrané na GitHubu, ne jen uložené v počítači.

Projekt před commitem a před pushem automaticky zkontroluje, jestli je kód v pořádku. Pokud se proces zastaví, není to tragédie. Jen je potřeba opravit chybu a zkusit to znovu.

<a id="8-kdyz-neco-nefunguje"></a>
## 8. Kdyz neco nefunguje

Chyby jsou normální součást práce. Neznamenají, že jste něco nenávratně pokazili.

### `node`, `npm` nebo `git` neni rozpoznan jako prikaz

1. Zavřete PowerShell.
2. Otevřete ho znovu.
3. Zkuste příkaz ještě jednou.

Když to nepomůže, instalace nástroje pravděpodobně neproběhla správně.

### `code` neni rozpoznan jako prikaz

Otevřete VS Code přes nabídku Start a použijte `File -> Open Folder...`.

### `npm install` skonci chybou

Zkontrolujte nejdřív:

```powershell
node -v
npm -v
```

Pokud tyto příkazy fungují, zavřete terminál a zkuste `npm install` znovu.

### Port 3000 je obsazeny

Next.js obvykle nabídne jiný port. Když se vás terminál zeptá, jestli chcete použít jiný port, potvrďte to.

### Commit se zastavi

Spusťte:

```powershell
npm run ts
npm run lint
```

### Push se zastavi

Spusťte:

```powershell
npm run build
```

### Nova stranka se nezobrazuje

Zkontrolujte:

- že se soubor opravdu jmenuje `page.tsx`,
- že je ve správné složce,
- že otevíráte adresu s `/cs/` na začátku.

### Kdy pozadat o pomoc

Požádejte o pomoc, když:

- jste vyzkoušeli základní kontrolu a stále nevíte, co dál,
- stejná chyba se opakuje pořád dokola,
- nejste si jistí, jestli opravujete správnou věc.

Když píšete učiteli nebo mentorovi, pošlete:

- co jste chtěli udělat,
- jaký příkaz jste spustili,
- co jste čekali, že uvidíte,
- co se místo toho stalo,
- ideálně screenshot terminálu nebo obrazovky.

To velmi zrychlí pomoc.

<a id="9-zadani-praxe"></a>
## 9. Zadani praxe

### Cil projektu

Cílem je vytvořit jednoduchou aplikaci **Bazar**, která umožní spolupracovníkům nabízet mezi sebou věci k prodeji nebo k přenechání zdarma.

Aplikace slouží jen pro zveřejnění nabídky a předání kontaktu. Platba nebude součástí aplikace. Uživatelé si ji vyřeší mezi sebou.

### Povinna cast

#### 1. Seznam nabidek

Vytvořte stránku se seznamem bazarových nabídek.

Každá nabídka v seznamu bude obsahovat:

- název věci,
- krátký popis,
- cenu nebo informaci, že je věc zdarma,
- kategorii,
- stav nabídky.

Stav nabídky může být například:

- dostupné,
- rezervováno,
- prodáno nebo předáno.

#### 2. Detail nabidky

Po kliknutí na nabídku se zobrazí detail nabídky.

Detail bude obsahovat:

- název věci,
- delší popis,
- cenu nebo informaci `zdarma`,
- kategorii,
- kontakt na nabízejícího,
- stav nabídky.

#### 3. Pridani nove nabidky

Vytvořte formulář pro přidání nové nabídky.

Formulář bude obsahovat:

- název věci,
- popis,
- cenu,
- možnost označit nabídku jako zdarma,
- kategorii,
- kontakt na nabízejícího.

Po odeslání formuláře se nová nabídka zobrazí v seznamu.

#### 4. Kategorie nabidek

Nabídky rozdělte do několika základních kategorií.

Doporučené kategorie:

- nábytek,
- dětské věci,
- oblečení,
- elektronika,
- knihy,
- ostatní.

Kategorie musí být viditelná v seznamu i v detailu nabídky.

#### 5. Zmena stavu nabidky

U nabídky musí být možné změnit její stav.

Minimálně bude možné rozlišit:

- dostupné,
- rezervováno,
- prodáno nebo předáno.

Tato část může být řešena jednoduše, například tlačítkem nebo výběrem ze seznamu.

### Volitelna rozsireni

Volitelné body jsou pro studenty, kteří dokončí povinnou část dříve nebo si chtějí vyzkoušet něco navíc.

#### 1. Vyhledavani

Přidejte vyhledávací pole, které umožní hledat nabídky podle názvu nebo popisu.

#### 2. Filtrovani nabidek

Přidejte možnost filtrovat nabídky podle:

- kategorie,
- stavu nabídky,
- toho, zda je nabídka zdarma.

#### 3. Obrazek nabidky

Umožněte k nabídce přidat obrázek.

Jednodušší varianta:

- použít připravené ilustrační obrázky,
- nebo zadat URL obrázku.

Pokročilejší varianta:

- umožnit nahrání obrázku z počítače.

#### 4. QR platba

U placené nabídky zobrazte možnost QR platby.

Aplikace nemusí skutečně zpracovávat platbu. Stačí například:

- zobrazit ukázkový QR kód,
- připravit místo, kde by QR kód byl,
- zobrazit informaci, že platbu si uživatelé řeší mezi sebou.

#### 5. Prihlaseni pres Google

Pokud budete chtít vyzkoušet pokročilejší rozšíření, můžete přidat přihlášení přes Google.

Po přihlášení může aplikace například:

- zobrazovat jméno přihlášeného uživatele,
- automaticky předvyplnit kontakt u nové nabídky,
- umožnit úpravu pouze vlastních nabídek,
- skrýt formulář pro nepřihlášené uživatele.

Tato část není povinná.

#### 6. Uprava nebo smazani vlastni nabidky

Přidejte možnost upravit nebo smazat již vytvořenou nabídku.

Jednodušší varianta:

- úpravu a smazání může provést kdokoliv.

Pokročilejší varianta:

- úpravu a smazání může provést pouze autor nabídky po přihlášení.

### Minimum pro uspesne splneni

Pro splnění by aplikace měla zvládnout:

- zobrazit seznam nabídek,
- zobrazit detail nabídky,
- přidat novou nabídku,
- zobrazit kategorii nabídky,
- měnit stav nabídky.

### Doporuceny postup prace

#### Prvni tyden

První týden je určený pro seznámení s projektem a vytvoření základní funkční části aplikace.

Doporučený postup:

1. První den projděte kroky 1 až 6 v této příručce.
2. Připravte si jednoduchou strukturu jedné nabídky.
3. Vytvořte několik ukázkových nabídek, na kterých budete aplikaci zkoušet.
4. Vytvořte stránku se seznamem nabídek.
5. Přidejte detail nabídky.

Na konci prvního týdne by aplikace měla umět zobrazit seznam nabídek a detail vybrané nabídky.

#### Druhy tyden

Druhý týden je určený pro dokončení povinných částí, úpravu vzhledu a případná volitelná rozšíření.

Doporučený postup:

1. Vytvořte formulář pro přidání nabídky.
2. Doplňte kategorii nabídky.
3. Přidejte možnost změnit stav nabídky.
4. Ověřte základní scénář: seznam, detail, přidání nové nabídky, změna stavu.
5. Upravte vzhled aplikace, aby byla přehledná.
6. Pokud stíháte, pokračujte volitelnými rozšířeními.

### Co se bude hodnotit

Hodnotit se bude hlavně:

- splnění povinných bodů,
- funkčnost aplikace,
- jednoduché a srozumitelné ovládání,
- přehlednost kódu,
- schopnost vysvětlit vlastní řešení.

Nejde o vytvoření dokonalého produktu. Důležité je pochopit základní principy a dokončit menší funkční celek.

### Vystup na konci praxe

Na konci praxe student odevzdá:

- funkční aplikaci,
- krátký popis toho, co aplikace umí,
- informaci, které povinné části jsou hotové,
- případně seznam volitelných rozšíření, která se podařilo dokončit.

<a id="10-tahak-pojmu-a-prikazu"></a>
## 10. Tahak pojmu a prikazu

### Kratky slovnicek

- `repozitář`: složka projektu sledovaná Gitem,
- `fork`: vaše vlastní kopie repozitáře na GitHubu,
- `clone`: stažení repozitáře do počítače,
- `branch`: větev, tedy oddělená pracovní linka pro změny,
- `commit`: uložený bod v historii změn,
- `stránka`: soubor `page.tsx`, který něco zobrazí v prohlížeči,
- `endpoint`: soubor `route.ts`, který vrací data.

### Tahak prikazu

```powershell
git --version
node -v
npm -v

git clone https://github.com/YOUR-USERNAME/blum-next-app-template.git
cd blum-next-app-template
code .

npm install
npm run db:migrate
npm run dev

git checkout -b moje-zmena
git add .
git commit -m "Popis zmeny"
git push -u origin moje-zmena
```

### Kde hledat dal

- VS Code pro Windows: <https://code.visualstudio.com/docs/setup/windows>
- Git setup: <https://docs.github.com/en/get-started/git-basics/set-up-git>
- Node.js download: <https://nodejs.org/en/download>
- Struktura projektu v Next.js: <https://nextjs.org/docs/app/getting-started/project-structure>
- Route handlers v Next.js: <https://nextjs.org/docs/app/api-reference/file-conventions/route>
- Dynamické adresy v Next.js: <https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes>
- Mermaid: <https://mermaid.js.org/intro/>

Tuto příručku berte jako první mapu. Nemá vás naučit všechno naráz. Má vás bezpečně dovést od čistého počítače až k první fungující změně v projektu.
