# Blum Next App Template

Tento projekt je připravený základ webové aplikace. Nemusíte teď rozumět všem technickým názvům. Pro začátek stačí, když podle kroků níže zvládnete nainstalovat nástroje, projekt spustit, udělat první malou změnu a uložit ji přes Git.

> Všechny příkazy v této příručce jsou psané pro Windows PowerShell.

<a id="obsah"></a>
## Obsah

- [Co vas ceka](#co-vas-ceka)
- [1. Nainstalujte si nastroje](#1-nainstalujte-si-nastroje)
- [2. Pripravte si Visual Studio Code](#2-pripravte-si-visual-studio-code)
- [3. Ziskejte vlastni kopii projektu](#3-ziskejte-vlastni-kopii-projektu)
- [4. Spustte projekt poprve](#4-spustte-projekt-poprve)
- [5. Jak se vyznat v projektu](#5-jak-se-vyznat-v-projektu)
- [6. Udelejte prvni malou zmenu](#6-udelejte-prvni-malou-zmenu)
- [7. Git a GitHub bez stresu](#7-git-a-github-bez-stresu)
- [8. Kdyz neco nefunguje](#8-kdyz-neco-nefunguje)
- [9. Tahak pojmu a prikazu](#9-tahak-pojmu-a-prikazu)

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

### Tri soubory, ktere budete potkavat nejcasteji

- `page.tsx` znamená stránku,
- `layout.tsx` znamená společný obal pro více stránek,
- `route.ts` znamená serverový endpoint.

### Jedna specialni slozka

V projektu už teď uvidíte složku [`src/app/[locale]`](src/app/%5Blocale%5D). To jen znamená, že část adresy v prohlížeči se mění podle jazyka. Proto vidíte adresu jako `/cs`.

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

### Co budete pouzivat pozdeji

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

Projekt před commitem a před pushem automaticky zkontroluje, jestli je kód v pořádku. Pokud se proces zastaví, není to tragédie. Jen je potřeba opravit chybu a zkusit to znovu.

<a id="8-kdyz-neco-nefunguje"></a>
## 8. Kdyz neco nefunguje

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

<a id="9-tahak-pojmu-a-prikazu"></a>
## 9. Tahak pojmu a prikazu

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
