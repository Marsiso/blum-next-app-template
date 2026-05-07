# Blum Next App Template

Tento repozitář je výchozí šablona pro zadání, které budete v dalších fázích rozvíjet do vlastního projektu. Cílem této příručky není vysvětlit úplně všechno do hloubky, ale dát vám pevný start: jak projekt spustit, jak se v něm orientovat, jak pracovat s Gitem a GitHubem a jak v Next.js App Routeru přidávat další části aplikace.

Šablona už obsahuje:

- základ aplikace v Next.js 16 s App Routerem,
- TypeScript ve strict režimu,
- formátování a linting přes Biome,
- Git hooky přes Husky,
- lokalizaci přes next-intl,
- databázi SQLite a ORM Drizzle,
- klientské načítání dat přes React Query,
- UI knihovnu Mantine.

Naopak ještě neobsahuje vaše konkrétní zadání. To znamená, že budete postupně přidávat vlastní stránky, endpointy, datové modely i UI.

## 1. Co si připravit

Než začnete, mějte nainstalované:

- Git,
- účet na GitHubu,
- Node.js s npm,
- editor, ideálně VS Code.

Repozitář doporučeně otevřete ve VS Code. V projektu už je připravené nastavení pro Biome ve [`.vscode/settings.json`](.vscode/settings.json) a doporučená rozšíření v [`.vscode/extensions.json`](.vscode/extensions.json).

## 2. Jak získat vlastní kopii projektu

Původní šablona bude pro vás pouze ke čtení, takže budete pracovat přes vlastní fork.

### Doporučený postup

1. Na GitHubu klikněte na `Fork` a vytvořte si vlastní kopii repozitáře.
2. Naklonujte si svůj fork do počítače.
3. Volitelně si přidejte původní repozitář jako `upstream`, abyste mohli přebírat nové změny ze šablony.

```bash
git clone https://github.com/YOUR-USERNAME/blum-next-app-template.git
cd blum-next-app-template
git remote add upstream https://github.com/Marsiso/blum-next-app-template.git
git remote -v
```

Co to znamená:

- `origin` je váš fork,
- `upstream` je původní šablona,
- změny budete pushovat do svého forku,
- pro jednotlivé úkoly budete vytvářet vlastní větve.

## 3. První spuštění projektu

Po naklonování projektu spusťte:

```bash
npm install
npm run db:migrate
npm run dev
```

Po úspěšném startu otevřete v prohlížeči adresu `http://localhost:3000`.

Co jednotlivé příkazy dělají:

- `npm install` nainstaluje závislosti z [`package.json`](package.json),
- `npm run db:migrate` aplikuje databázové migrace definované přes Drizzle,
- `npm run dev` spustí vývojový Next.js server.

### Proč je potřeba migrace databáze

Šablona používá lokální SQLite databázi v souboru `sqlite.db`. Struktura databáze vzniká z migrací ve složce [`src/db/migrations`](src/db/migrations). Už teď tam najdete například:

- [`src/db/migrations/0000_create-system-setting-table.sql`](src/db/migrations/0000_create-system-setting-table.sql),
- [`src/db/migrations/0001_seed-is-maintenance-system-setting.sql`](src/db/migrations/0001_seed-is-maintenance-system-setting.sql).

První migrace vytvoří tabulku a druhá do ní vloží ukázková data pro maintenance mód.

## 4. Běžný pracovní postup

V běžné práci se budete pohybovat přibližně takto:

1. stáhnete si novinky ze šablony,
2. vytvoříte novou větev,
3. provedete změny,
4. otestujete je lokálně,
5. vytvoříte commit,
6. pošlete větev do svého forku,
7. otevřete pull request do své hlavní větve ve vlastním forku.

Příklad:

```bash
git checkout main
git pull origin main
git checkout -b feature/homepage-cards
```

Po dokončení práce:

```bash
git status
git add .
git commit -m "Add homepage cards"
git push -u origin feature/homepage-cards
```

Pak na GitHubu otevřete pull request z větve `feature/homepage-cards` do větve `main` ve svém vlastním forku.

### Jak přebrat změny z původní šablony

Pokud autor šablony zveřejní novou verzi, můžete si ji stáhnout takto:

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

V projektu je navíc připravený hook [`.husky/post-merge`](.husky/post-merge), který po mergi umí spustit `npm i`, pokud se změnil `package-lock.json`.

## 5. Skripty v package.json

Nejdůležitější skripty najdete v [`package.json`](package.json):

```json
{
  "dev": "next dev",
  "build": "next build",
  "start": "next start",
  "lint": "biome check",
  "format": "biome format --write",
  "ts": "tsc --noEmit",
  "db:generate": "drizzle-kit generate",
  "db:migrate": "drizzle-kit migrate",
  "db:push": "drizzle-kit push",
  "db:studio": "drizzle-kit studio"
}
```

Prakticky:

- `npm run dev` používáte při vývoji,
- `npm run ts` kontroluje TypeScript,
- `npm run lint` kontroluje styl, lint a organizaci importů přes Biome,
- `npm run format` zapisuje formátování do souborů,
- `npm run build` ověří, že aplikace jde sestavit pro produkci,
- `npm run db:generate` vytvoří novou migraci po změně schématu,
- `npm run db:migrate` spustí migrace,
- `npm run db:studio` otevře Drizzle Studio nad databází.

## 6. Proč vám někdy nejde commit nebo push

Repozitář používá Husky, tedy Git hooky. Jsou to skripty, které se spustí automaticky při určitých Git akcích.

V tomto projektu platí:

- [`.husky/pre-commit`](.husky/pre-commit) spouští `npm run ts && npm run lint`,
- [`.husky/pre-push`](.husky/pre-push) spouští `npm run ts && npm run lint && npm run build`.

To znamená:

- pokud máte TypeScript chybu, commit se zastaví,
- pokud máte špatně naformátovaný kód, commit se zastaví,
- pokud se aplikace nesestaví, push se zastaví.

Není to chyba GitHubu ani Git-u. Je to ochrana kvality kódu.

## 7. Technologie použité v šabloně

### Next.js 16

Hlavní framework aplikace. Používá App Router a souborové routování. Konfigurace je v [`next.config.ts`](next.config.ts).

### TypeScript

Projekt běží ve strict režimu, viz [`tsconfig.json`](tsconfig.json). To znamená, že vám TypeScript bude hlídat i chyby, které by v čistém JavaScriptu snadno prošly.

### Biome

Biome nahrazuje kombinaci formatteru a linteru. Konfigurace je v [`biome.json`](biome.json).

### next-intl

Knihovna pro lokalizaci. Definice locales je v [`src/i18n/routing.ts`](src/i18n/routing.ts), načítání překladů v [`src/i18n/request.ts`](src/i18n/request.ts) a české texty v [`messages/cs.json`](messages/cs.json).

### Drizzle ORM + SQLite

Databázová vrstva. Připojení je v [`src/db/index.ts`](src/db/index.ts), schémata v [`src/db/schemas`](src/db/schemas) a nastavení migrací v [`drizzle.config.ts`](drizzle.config.ts).

### React Query

Používá se pro klientské načítání dat a cachování. Uvidíte ho například v [`src/hooks/useSystemSettings.ts`](src/hooks/useSystemSettings.ts) a v [`src/components/infrastructure/Providers.tsx`](src/components/infrastructure/Providers.tsx).

### Mantine

UI knihovna pro komponenty a layout. Používá se například v [`src/components/layout/PageLayout.tsx`](src/components/layout/PageLayout.tsx) a [`src/components/infrastructure/MaintenanceModal.tsx`](src/components/infrastructure/MaintenanceModal.tsx).

## 8. Jak je projekt uspořádaný

Zjednodušený pohled na strukturu:

```text
src/
  app/           routy, layouty, stránky, API endpointy
  components/    znovupoužitelné React komponenty
  db/            databáze, schémata, migrace
  helpers/       pomocné funkce
  hooks/         vlastní React hooky
  i18n/          konfigurace lokalizace
  types/         sdílené typy a konstanty
messages/        překlady
public/          veřejné statické soubory
```

Root projektu pak obsahuje hlavně konfigurační soubory jako [`package.json`](package.json), [`biome.json`](biome.json), [`tsconfig.json`](tsconfig.json), [`next.config.ts`](next.config.ts) nebo [`drizzle.config.ts`](drizzle.config.ts).

## 9. Základy Next.js App Routeru

Next.js App Router používá konvence názvů souborů. Nemusíte ručně psát router jako v některých jiných frameworcích, protože routy vznikají ze složek a názvů souborů.

Nejdůležitější konvence:

- `page.tsx` vystaví stránku,
- `layout.tsx` obalí podřízené stránky společným rozvržením,
- `route.ts` vystaví endpoint,
- složka jako `[locale]` nebo `[id]` znamená dynamický segment URL.

### Co v šabloně najdete už teď

#### Root route

Soubor [`src/app/page.tsx`](src/app/page.tsx) neobsahuje běžnou stránku, ale přesměrování na výchozí locale:

```tsx
import { redirect } from "next/navigation";
import { routing } from "@/i18n/routing";

export default function RootPage() {
  redirect(routing.defaultLocale);
}
```

To znamená, že při otevření `/` skončíte na `/cs`.

#### Locale layout

Soubor [`src/app/[locale]/layout.tsx`](src/app/%5Blocale%5D/layout.tsx) je klíčový. Dělá tři důležité věci:

1. přečte `locale` z URL,
2. ověří, že je locale platné,
3. obalí aplikaci providery a společným layoutem.

Zjednodušeně:

```tsx
export default async function LocaleLayout({ children, params }: LayoutProps<"/[locale]">) {
  const { locale } = await params;

  if (!hasLocale(routing.locales, locale)) {
    notFound();
  }

  return <PageLayout>{children}</PageLayout>;
}
```

Důležitý detail: v novějších verzích Next.js jsou `params` promise, proto v kódu vidíte `await params`.

#### Middleware pro locale routing

Soubor [`src/proxy.ts`](src/proxy.ts) používá `next-intl` middleware. Ten pomáhá správně směrovat locale-aware routy.

#### Stránka s překlady

V [`src/app/[locale]/page.tsx`](src/app/%5Blocale%5D/page.tsx) vidíte použití `getTranslations()` a `generateMetadata()`. Tím se ukazuje, že App Router umí řešit nejen UI, ale i metadata stránky na serveru.

## 10. Praktická exkurze šablonou

Nejlepší způsob, jak pochopit tuto šablonu, je sledovat jednu konkrétní funkci od databáze až po obrazovku. Tady je to maintenance mód.

### Krok 1: databázové schéma

V [`src/db/schemas/system-setting.schema.ts`](src/db/schemas/system-setting.schema.ts) je tabulka `systemSetting`:

```ts
export const systemSetting = sqliteTable("systemSetting", {
  name: text().primaryKey(),
  value: text().notNull(),
});
```

Tahle tabulka ukládá jednoduché dvojice `name` -> `value`.

### Krok 2: API endpoint

V [`src/app/api/system-settings/route.ts`](src/app/api/system-settings/route.ts) je endpoint `GET /api/system-settings`.

Ten:

- načte vybraná data z databáze,
- složí z nich JSON odpověď,
- vrátí ji klientovi.

To je základní příklad REST endpointu pro čtení dat.

### Krok 3: klientské načtení dat

V [`src/hooks/useSystemSettings.ts`](src/hooks/useSystemSettings.ts) je vlastní hook nad React Query. Ten dělá `fetch("/api/system-settings")`, kontroluje `response.ok` a vrací data do klientské části aplikace.

### Krok 4: použití v UI

V [`src/components/infrastructure/MaintenanceModal.tsx`](src/components/infrastructure/MaintenanceModal.tsx) se tato data použijí k tomu, aby se podle nastavení zobrazil maintenance stav.

Takto vypadá typický tok dat v moderní webové aplikaci:

```text
SQLite -> Drizzle -> route.ts -> JSON response -> React Query hook -> React komponenta
```

## 11. Základy REST architektury

REST je běžný způsob, jak si frontend a backend předávají data přes HTTP.

Základní pojmy:

- `endpoint` je adresa, na kterou klient posílá požadavek,
- `request` je požadavek klienta,
- `response` je odpověď serveru,
- `JSON` je častý formát dat,
- HTTP metoda říká, co chceme udělat.

Typické HTTP metody:

- `GET` pro čtení dat,
- `POST` pro vytvoření nových dat,
- `PUT` nebo `PATCH` pro úpravu,
- `DELETE` pro smazání.

V této šabloně je zatím ukázaný hlavně `GET`, tedy čtecí scénář. To je v pořádku, protože pro začátek je důležité pochopit samotný tok požadavku a odpovědi.

## 12. Jak přidat novou stránku

Tento projekt používá locale segment `[locale]`, takže většinu běžných stránek budete přidávat pod něj.

Například stránku `O aplikaci` můžete přidat takto:

```text
src/app/[locale]/about/page.tsx
```

Ukázkový obsah:

```tsx
export default function AboutPage() {
  return <h1>O aplikaci</h1>;
}
```

Výsledek:

- `/cs/about` zobrazí tuto stránku,
- nad stránkou se automaticky použije layout z [`src/app/[locale]/layout.tsx`](src/app/%5Blocale%5D/layout.tsx).

Poznámka: tento konkrétní soubor zatím v repozitáři není. Je to ilustrační příklad, jak byste takovou stránku přidali.

## 13. Jak přidat vnořený layout

Pokud chcete, aby skupina stránek sdílela vlastní wrapper navíc, vytvoříte další `layout.tsx` v nižší složce.

Například:

```text
src/app/[locale]/dashboard/layout.tsx
src/app/[locale]/dashboard/page.tsx
```

Ukázka:

```tsx
import type { PropsWithChildren } from "react";

export default function DashboardLayout({ children }: PropsWithChildren) {
  return (
    <section>
      <h1>Dashboard</h1>
      {children}
    </section>
  );
}
```

Co se stane:

- nejdřív se použije root layout,
- potom locale layout,
- potom dashboard layout,
- a nakonec konkrétní `page.tsx`.

Právě to je jedna z hlavních výhod App Routeru.

## 14. Jak přidat nový endpoint

Endpoint přidáte souborem `route.ts`.

Například jednoduchý testovací endpoint:

```text
src/app/api/ping/route.ts
```

Ukázka:

```ts
export function GET() {
  return Response.json({ message: "pong" });
}
```

Po spuštění aplikace by odpovídal na adrese `/api/ping`.

Tohle je dobrý první krok, když si chcete App Router endpointy osahat bez databáze.

## 15. Jak fungují dynamické routy s identifikátorem

Dynamický segment znamená, že část URL není pevná, ale mění se podle hodnoty v adrese.

V šabloně už jeden dynamický segment máte: [`src/app/[locale]/layout.tsx`](src/app/%5Blocale%5D/layout.tsx). Segment `[locale]` odpovídá například hodnotě `cs`.

Stejný princip použijete třeba pro detail studenta podle ID:

```text
src/app/[locale]/students/[id]/page.tsx
```

Ukázka:

```tsx
export default async function StudentDetailPage(props: PageProps<"/[locale]/students/[id]">) {
  const { id } = await props.params;

  return <h1>Detail studenta {id}</h1>;
}
```

Příklad adres:

- `/cs/students/1`,
- `/cs/students/25`,
- `/cs/students/abc`.

Pamatujte, že URL parametr je běžně string. Pokud chcete číslo, musíte si ho sami převést a zkontrolovat.

## 16. Jak funguje lokalizace v této šabloně

Lokalizace je postavená na `next-intl`.

Kde co hledat:

- [`src/i18n/routing.ts`](src/i18n/routing.ts) obsahuje seznam povolených locales,
- [`src/types/locale.ts`](src/types/locale.ts) obsahuje typy pro locale kódy,
- [`src/helpers/locale.ts`](src/helpers/locale.ts) obsahuje helper pro ověřování locale,
- [`src/i18n/request.ts`](src/i18n/request.ts) načítá správný soubor s překlady,
- [`messages/cs.json`](messages/cs.json) obsahuje české texty.

Pokud budete chtít přidat další jazyk, nestačí vytvořit jen nový JSON soubor. Musíte také rozšířit konfiguraci locales.

## 17. Co sledovat v existujícím kódu jako první

Pokud jste v Next.js noví, začněte tímto pořadím:

1. [`src/app/page.tsx`](src/app/page.tsx)
2. [`src/app/[locale]/layout.tsx`](src/app/%5Blocale%5D/layout.tsx)
3. [`src/app/[locale]/page.tsx`](src/app/%5Blocale%5D/page.tsx)
4. [`src/proxy.ts`](src/proxy.ts)
5. [`src/app/api/system-settings/route.ts`](src/app/api/system-settings/route.ts)
6. [`src/hooks/useSystemSettings.ts`](src/hooks/useSystemSettings.ts)
7. [`src/db/schemas/system-setting.schema.ts`](src/db/schemas/system-setting.schema.ts)

Tohle pořadí vám dá dobrý přehled o tom:

- jak se skládá routování,
- kde vzniká UI,
- kde běží serverová logika,
- kde se napojují data.

## 18. Nejčastější začátečnické chyby

### Commit neprojde

Nejčastější příčina: neprojde `npm run ts` nebo `npm run lint`.

Řešení:

```bash
npm run ts
npm run lint
```

Podívejte se na chybu a opravte ji dřív, než commit zopakujete.

### Push neprojde

Nejčastější příčina: neprojde `npm run build`.

Řešení:

```bash
npm run build
```

### Endpoint vrací chybu

Zkontrolujte:

- jestli běží aplikace,
- jestli jste spustili `npm run db:migrate`,
- jestli cesta endpointu odpovídá umístění souboru `route.ts`.

### Překlady se nenačítají

Zkontrolujte:

- jestli je locale v [`src/i18n/routing.ts`](src/i18n/routing.ts),
- jestli existuje odpovídající soubor v [`messages`](messages),
- jestli používáte správný klíč z JSON souboru.

## 19. Co si z této šablony odnést

Pokud si máte z prvního týdne odnést jen několik hlavních bodů, jsou to tyto:

1. Git slouží k verzování a GitHub ke spolupráci nad repozitářem.
2. V Next.js App Routeru vznikají routy ze složek a speciálních názvů souborů.
3. `page.tsx` dělá stránku, `layout.tsx` sdílí UI a `route.ts` dělá endpoint.
4. Dynamické segmenty jako `[locale]` nebo `[id]` čtou hodnotu z URL.
5. Data často tečou ve směru databáze -> endpoint -> hook -> komponenta.
6. TypeScript, Biome a Husky nejsou překážka, ale ochrana proti chybám.

## 20. Doporučené oficiální dokumentace

Neučte se vše zpaměti. Naučte se hledat správné zdroje.

- Next.js Project Structure: <https://nextjs.org/docs/app/getting-started/project-structure>
- Next.js Route Handlers: <https://nextjs.org/docs/app/api-reference/file-conventions/route>
- Next.js Dynamic Routes: <https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes>
- GitHub Docs - About Git: <https://docs.github.com/en/get-started/using-git/about-git>
- GitHub Docs - GitHub flow: <https://docs.github.com/en/get-started/using-github/github-flow>
- Drizzle ORM Overview: <https://orm.drizzle.team/docs/overview>
- Biome Getting Started: <https://biomejs.dev/guides/getting-started/>

## 21. Krátký tahák příkazů

```bash
npm install
npm run db:migrate
npm run dev

npm run ts
npm run lint
npm run format
npm run build

git checkout -b feature/my-change
git add .
git commit -m "Describe change"
git push -u origin feature/my-change
```

Tohle README berte jako startovní mapu. Až budete pokračovat v zadání, budete se do něj vracet hlavně ve chvílích, kdy si budete potřebovat ujasnit, kam patří nová stránka, jak vytvořit endpoint nebo proč Git zastavil commit.
