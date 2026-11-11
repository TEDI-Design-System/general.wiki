# TEDI kogukonnapäeva töötuba

Kõik, mida töötoa ajal vaja läheb, kasutamise järjekorras.

## Tänane töökirje

Issue: Angular [**#868**](https://github.com/TEDI-Design-System/angular/issues/868), React [**#1093**](https://github.com/TEDI-Design-System/react/issues/1093)

| | Muster | Näide (Angular) |
|---|---|---|
| Haru | `feat/<issue>-<komponendi-nimi>` | `feat/868-info-banner` |
| Commit | `feat(<komponendi-nimi>): <mida tegid> #<issue>` | `feat(info-banner): add community info banner #868` |

Asenda `<komponendi-nimi>` oma komponendi nimega ja `<issue>` oma teegi issue numbriga (React: `1093`). Commit nõuab issue numbrit ja vähemalt 10-tähemärgist pealkirja. Rohkem: [Commit convention](https://github.com/TEDI-Design-System/general/wiki/Commit-convention).

## Kaks võimalust alustada

1. **Oma projekti koodist.** Võta komponent projektist, millega töötad.
2. **Oma projekti Figmast.** Agent loeb disaini Figma MCP kaudu. Vajad Figma Dev- või Full-kohta.

Vali midagi väikest. Komponent jõuab avalikku pull requesti, seega vali selline, mida tohid avaldada.

## 1. Fork ja GitHub Pages

Repositooriumid: [Angular](https://github.com/TEDI-Design-System/angular) · [React](https://github.com/TEDI-Design-System/react)

1. Klõpsa **Fork** ja **eemalda linnuke** valikult **Copy the `rc` branch only**.
2. Forgis **Settings → Pages**: **Source** = **GitHub Actions**.
3. Vahekaart **Actions**: **I understand my workflows, go ahead and enable them**.
4. **Settings → Environments**: loo või ava `github-pages`, „Deployment branches and tags“ = **No restriction**.

Iga haru, mille forki üles lükkad, ilmub aadressile `https://<kasutaja>.github.io/<angular|react>/<haru>/`.

## 2. Klooni ja käivita

Vaja on Node.js 24 ja npm 11 või uuemat (`node -v`, `npm -v`). Node'i saad [nodejs.org](https://nodejs.org/) lehelt. Kui kasutad nvm-i, käivita repositooriumi kaustas `nvm install`.

```bash
git clone https://github.com/<kasutaja>/<angular|react>.git
cd <angular|react>
npm install
npm start          # Storybook: Angular 6006, React 4400
git switch -c feat/<issue>-<komponendi-nimi>
```

## 3. AI agent ja contributing skill

Skill `contributing` tuleb repoga kaasa (`.agents/skills/contributing/`). Lisaseadistust pole vaja.

| Agent | Käivitamine |
|---|---|
| Claude Code | `/contributing` |
| GitHub Copilot (VS Code, CLI) | `/contributing` või küsi nime järgi |
| Cursor | Agent-vestluses `/contributing` |
| Codex | `$contributing` |
| Gemini CLI | küsi nime järgi |

AI subscriptionit pole? Anna märku, jagame Claude API võtme. Claude Code'i paigaldus:

```bash
curl -fsSL https://claude.ai/install.sh | bash
export ANTHROPIC_API_KEY=<võti>
claude
```

## 4. MCP serverid

### Chrome DevTools MCP (soovitatav)

Agent avab su story Storybookis, klõpsab selle läbi, proovib klaviatuuriga ja parandab, mida näeb.

```bash
claude mcp add chrome-devtools --scope user npx chrome-devtools-mcp@latest
```

Teised agendid: [chrome-devtools-mcp README](https://github.com/ChromeDevTools/chrome-devtools-mcp).

### Figma MCP (ainult Figma-teekond)

Ametlik juhend: [Figma remote MCP server installation](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/).

```bash
claude mcp add --scope user --transport http figma https://mcp.figma.com/mcp
```

Seejärel Claude Code'is `/mcp` → **figma** → **Authenticate**.

Figmas paremklõpsa komponendi raamil ja vali **Copy link to selection**. Lingis peab olema `node-id=`. View- ja Collab-kohal on ainult 20 päringut kuus ([piirangud](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)).

## 5. Prompt

Käivita oskus `contributing` ja kirjelda oma sõnadega, mida tahad teha. Ütle talle:

- kust komponent tuleb: tee sinu projektis või Figma link
- et tegu on **community** komponendiga, muidu sihib oskus rangemat TEDI-Ready taset

Ülejäänu, näiteks lugude kirjutamise ja Storybookis kontrollimise, küsib või pakub oskus ise. Võid kirjutada eesti keeles.

Koodi-teekonnal anna agendile tee komponendini oma projektis. Kui agent küsib luba seda lugeda, luba.

Vaata tulemus üle: tokenite asemel hardcoded värvid, käsitsi tehtud ARIA, puuduvad olekud (hover, focus, disabled, error).

## 6. Commit, push ja pull request

```bash
git add .
git commit -m "feat(<komponendi-nimi>): <mida tegid> #<issue>"
git push -u origin feat/<issue>-<komponendi-nimi>
```

1. Forgi vahekaardil **Actions** jookseb **Continuous Deployment** (mõni minut).
2. Kui see on valmis, ava oma Storybook aadressil `https://<kasutaja>.github.io/<angular|react>/<haru>/` ja kontrolli, et see avaneb ja sinu komponent on seal olemas (Community all). Kui ei ole, vaata [Tõrkeotsingut](#tõrkeotsing).
3. Ava pull request: forgis **Contribute → Open pull request**, base repository `TEDI-Design-System/<angular|react>`, base `rc`. Draft sobib.
   CLI-ga: `gh pr create --repo TEDI-Design-System/<angular|react> --base rc --draft --fill`
4. Lisa PR-i kirjeldusse oma Storybooki link.

## Tõrkeotsing

| Sümptom | Lahendus |
|---|---|
| Deploy ebaõnnestub sammul `Setup Pages` | `github-pages` keskkond puudub või on piiratud (samm 1.4) |
| Iga deploy näitab punast ❌ | Fork loodi ainult `rc` haruga. Kahjutu, võid ignoreerida |
| Pärast push'i ei käivitu ükski töövoog | Forgis pole Actions lubatud. Luba ja käivita **Continuous Deployment** käsitsi |
| Pages näitab 404 | Deploy alles käib või tee on vale: `/<repo>/<haru>/` |
| Storybook avaneb, aga komponenti pole | Kontrolli, et commit sisaldab loo faili ja et vaatad õiget haru. Värskenda lehte ilma vahemäluta |
| Oskust ei leita (Windows) | `git config --global core.symlinks true`, Windowsis arendajarežiim sisse, klooni uuesti |
| Commit lükatakse tagasi | Töökirje number puudub või pealkiri on lühem kui 10 tähemärki |
| Figma „can't access file“ | Figma konto ei saa faili brauseris avada või lingis pole `node-id` |
| Figma päringud said otsa | View/Collab koht. Mine üle koodi-teekonnale |
| Chrome DevTools MCP ei ühendu | Taaskäivita agent pärast serveri lisamist, kontrolli, et `npx` töötab |

## Lisaks

- [Contributor workflow](https://github.com/TEDI-Design-System/general/wiki/Contributor-workflow)
- [Community komponendid ja Definition of Done](https://github.com/TEDI-Design-System/general/wiki/Definition-of-Done#community-components)
- [TEDI Slack](https://join.slack.com/t/tedisystem/shared_invite/zt-3hd8tnjf7-Z1smXI~ns0p8E2cxoFUKbQ)
