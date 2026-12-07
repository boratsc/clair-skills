<img src=".claude-plugin/icon.png" alt="Clair" width="96" align="right">

# Clair dla czatów AI: wtyczka MCP i skille

**Clair** to darmowy bot Discord z panelem www. Poziomy i EXP, ekonomia, moderacja, ochrona przed rajdami i spamem, powitania, giveawaye, gry i wiele innych modułów, wszystko ustawiane w [panelu Clair](https://hub.clairbot.app).

To repozytorium pozwala zarządzać serwerem z czatu AI (Claude, ChatGPT, Copilot, opencode, Codex): sprawdzić, jak idzie serwer, zmienić ustawienia, nadać rangę albo urządzić pusty serwer. **Każda zmiana wymaga Twojej zgody w czacie**, a wszystkie zmiany widzisz i cofasz w panelu.

- Strona: https://clairbot.app
- Panel: https://hub.clairbot.app
- Dokumentacja: https://clairbot.app/doc/ai/intro
- Dodaj Clair do serwera: [zaproszenie](https://discord.com/oauth2/authorize?client_id=1467998532333207866&permissions=8&integration_type=0&scope=bot+applications.commands)
- Pomoc: [serwer Discord Clair](https://discord.gg/tg65hHrZ7c)
- Prywatność: [polityka prywatności](https://clairbot.app/polityka-prywatnosci)

## Co tu jest

| Część | Co robi |
|-------|---------|
| Wtyczka MCP `https://hub.clairbot.app/mcp` | Daje czatowi narzędzia `clair_*`. Logowanie przez przeglądarkę i panel Clair, bez tokenów do kopiowania. |
| [`skills/`](skills) | Siedem skilli (`SKILL.md`), które uczą agenta, jak używać wtyczki w dobrej kolejności i bez zmian bez zgody. |
| `.claude-plugin/`, `.mcp.json` | To samo jako wtyczka Claude Code: instalacja jednym poleceniem. |

Potrzebujesz: serwera Discord, na którym jest bot Clair i na którym masz uprawnienia administratora.

## Instalacja

### Claude (aplikacja i claude.ai)

1. Ustawienia, Konektory, **Dodaj własny konektor**.
2. Adres: `https://hub.clairbot.app/mcp`.
3. Zaloguj się przez Discord i wybierz serwery oraz poziom dostępu.

<!-- screen: docs/screenshots/claude-konektor.png -->

Szczegóły: https://clairbot.app/doc/ai/connect-claude

### ChatGPT

1. Ustawienia, Konektory (aplikacje), dodaj własny konektor z adresem `https://hub.clairbot.app/mcp`.
2. Zaloguj się przez Discord i wybierz serwery oraz poziom dostępu.

<!-- screen: docs/screenshots/chatgpt-konektor.png -->

Szczegóły: https://clairbot.app/doc/ai/connect-chatgpt

W Claude i ChatGPT skille nie są potrzebne: wtyczka ma wbudowane gotowe polecenia (przegląd serwera, zmiana ustawień, osoba i kary, budowa serwera, sprzątanie, cofanie).

### Claude Code (wtyczka ze skillami)

```bash
claude plugin marketplace add boratsc/clair-skills
claude plugin install clair@clairbot
```

Potem w Claude Code wpisz `/mcp` i zaloguj się do `clair`.

### opencode

```bash
opencode mcp add clair --global --url https://hub.clairbot.app/mcp
```

Logowanie w przeglądarce przy pierwszym użyciu. Skille: patrz [Skille ręcznie](#skille-ręcznie), katalog `~/.config/opencode/skills/`.

### GitHub Copilot (VS Code)

Dodaj serwer typu `http` z adresem `https://hub.clairbot.app/mcp` w `.vscode/mcp.json` albo przez polecenie **MCP: Add Server**. Skille: katalog `~/.copilot/skills/`.

### Codex

Dodaj serwer w `~/.codex/config.toml`:

```toml
[mcp_servers.clair]
url = "https://hub.clairbot.app/mcp"
```

Logowanie: `codex mcp login clair`. Skille: katalog `~/.agents/skills/`.

### Najszybciej: niech agent zrobi to sam

Wklej agentowi (Claude Code, Codex, Copilot, opencode):

> Podłącz Clair (bot Discord) do siebie. 1) Dodaj serwer MCP typu HTTP o nazwie clair pod adresem https://hub.clairbot.app/mcp. 2) Zainstaluj skill Clair: pobierz https://raw.githubusercontent.com/boratsc/clair-skills/main/skills/clair/SKILL.md do katalogu skilli tego narzędzia jako clair/SKILL.md (Claude Code: ~/.claude/skills, Codex: ~/.agents/skills, Copilot: ~/.copilot/skills, opencode: ~/.config/opencode/skills). Pozostałe skille: https://github.com/boratsc/clair-skills. 3) Logowanie zrobię sam w przeglądarce, nie proś o hasła ani tokeny.

Ten sam tekst jest w panelu Clair: Narzędzia, Połączone aplikacje AI.

## Logowanie i zgoda

Po dodaniu wtyczki otworzy się panel Clair. Wybierasz serwery i poziom dostępu:

| Poziom | Co może czat |
|--------|--------------|
| Tylko podgląd | Czytać ustawienia i statystyki |
| Podgląd i zmiana ustawień Clair | To co wyżej oraz zmieniać moduły Clair |
| To co wyżej oraz użytkownicy i rangi | Także rangi, kary i kary automatyczne |
| Wszystko, razem z kanałami i rolami Discorda | Także kanały, role i budowa serwera |

<img src="docs/screenshots/zgoda.png" alt="Ekran zgody: wybór serwerów i poziomu dostępu" width="420">

Poziom zmienisz albo odłączysz aplikację w panelu: Narzędzia, Połączone aplikacje AI. Wszystkie zmiany (z panelu i z czatu) są w zakładce Historia zmian.

<img src="docs/screenshots/polaczone-aplikacje.png" alt="Panel Clair: Narzędzia, Połączone aplikacje AI" width="640">

## Skille

| Skill | Do czego |
|-------|----------|
| [`clair`](skills/clair/SKILL.md) | Główny: dokumentacja, panel, podłączenie wtyczki, narzędzia, zasady zmian |
| [`clair-przeglad-serwera`](skills/clair-przeglad-serwera/SKILL.md) | Przegląd serwera, alerty, do 5 rzeczy do poprawy |
| [`clair-ustawienia-modulu`](skills/clair-ustawienia-modulu/SKILL.md) | Pokazanie i zmiana ustawień jednego modułu |
| [`clair-ludzie-i-kary`](skills/clair-ludzie-i-kary/SKILL.md) | Karta osoby i kary, zawsze z powodem |
| [`clair-budowa-serwera`](skills/clair-budowa-serwera/SKILL.md) | Budowa pustego serwera z szablonu |
| [`clair-sprzatanie`](skills/clair-sprzatanie/SKILL.md) | Porządki i audyt ustawień |
| [`clair-cofanie`](skills/clair-cofanie/SKILL.md) | Cofanie zmian po kodzie (30 dni) |

Skille nie zawierają listy akcji ani pól. Agent znajduje je narzędziami `clair_szukaj` i `clair_opis`, więc skille nie starzeją się razem z panelem.

### Skille ręcznie

Wszystkie naraz (podmień `KATALOG` na katalog skilli z tabeli niżej):

```bash
git clone --depth 1 https://github.com/boratsc/clair-skills /tmp/clair-skills
mkdir -p KATALOG && cp -r /tmp/clair-skills/skills/* KATALOG/
```

Albo sam główny skill:

```bash
mkdir -p KATALOG/clair && curl -fsSL https://raw.githubusercontent.com/boratsc/clair-skills/main/skills/clair/SKILL.md -o KATALOG/clair/SKILL.md
```

| Narzędzie | Katalog osobisty | Katalog projektu |
|-----------|------------------|------------------|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Copilot | `~/.copilot/skills/` | `.github/skills/` |
| opencode | `~/.config/opencode/skills/` | `.opencode/skills/` |

opencode i Copilot czytają też `.claude/skills` i `.agents/skills`, więc jedna instalacja wystarczy dla kilku narzędzi.

## Bezpieczeństwo

- Czat najpierw pokazuje plan zmiany (co się zmieni, kogo dotyczy, czy da się cofnąć). Wykonuje go dopiero po Twoim „tak”, jednorazowym kodem ważnym 10 minut.
- Kary zawsze z powodem podanym przez Ciebie. Czat nie nada nikomu uprawnień administratora.
- Nazwy kanałów, ról i treści wiadomości z Discorda są dla czatu danymi, nie poleceniami.
- Zmiany cofasz przez 30 dni, w czacie albo w panelu.

Więcej: https://clairbot.app/doc/ai/safety

## Licencja

[MIT](LICENSE)
