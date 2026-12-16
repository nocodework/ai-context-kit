<div align="center">

[English](README.md) · **Polski**

# ai-context-kit

Zbuduj raz **plik kontekstu o sobie i o firmie** — a potem wrzuć go do dowolnego narzędzia AI, żeby każda odpowiedź była celniejsza i w Twoim stylu. Dwa skille do Claude Code, które przeprowadzają wywiad, plus zwykłe szablony Markdown, jeśli nie używasz Claude Code.

[![licencja: MIT](https://img.shields.io/badge/licencja-MIT-7C3AED.svg)](LICENSE)
![format: Markdown](https://img.shields.io/badge/format-Markdown-3B82F6)
![działa z](https://img.shields.io/badge/dzia%C5%82a%20z-ChatGPT%20·%20Claude%20·%20Gemini%20·%20Cursor-22C55E)

<img src="docs/use-everywhere.pl.svg" width="760" alt="Jeden plik kontekstu używany w ChatGPT, Claude, Gemini, Cursor i CLAUDE.md">

</div>

## Po co

Asystent AI jest tak dobry, jak kontekst, który mu dasz. Większość ludzi w kółko przepisuje te same fakty — kim są, czym zajmuje się firma, kim są klienci — do każdego nowego czatu. A potem odpowiedzi są generyczne, bo model zgaduje.

Ten zestaw pomaga spisać ten kontekst **raz**, jako czysty Markdown, i używać go wszędzie. To nudny fundament, dzięki któremu wszystko inne (oferty, treści, odpowiedzi dla klientów, kod) wychodzi w Twoim głosie, a nie obcym.

Dwa elementy, bo zmieniają się w różnym tempie:

- **personal-context** — kim jesteś *Ty*: rola, doświadczenie, jak pracujesz, jak AI ma Ci pomagać.
- **company-context** — czym jest *firma*: oferta, klienci, persony, pozycjonowanie, głos marki, częste pytania.

## Dwa sposoby na zbudowanie

**Z [Claude Code](https://claude.com/claude-code) (wywiad):** zainstaluj skill, odpal, odpowiedz na kilka pytań. Skill dopytuje o luki, podpowiada, czego brakuje, i pisze plik za Ciebie.

Jedna komenda w Claude Code:

```
/plugin install ai-context-kit --marketplace nocodework/ai-context-kit
```

Na Claude Code starszym niż 2.1.275: `/plugin marketplace add nocodework/ai-context-kit`, potem `/plugin install ai-context-kit@ai-context-kit`. Albo sklonuj i zainstaluj ręcznie:

```bash
git clone https://github.com/nocodework/ai-context-kit
cd ai-context-kit && ./install.sh
```

Potem w Claude Code: *„zbuduj mój kontekst osobisty”* albo *„zbuduj kontekst firmy”* (skille działają po polsku — pytają i piszą w Twoim języku). Wynik: `personal-context.md` / `company-context.md` w katalogu, w którym uruchomiłeś Claude Code. Później *„odśwież mój kontekst”* przejrzy istniejący plik i zaktualizuje to, co się zdezaktualizowało. Aktualizacja skilli po zmianie repo: `git pull && ./install.sh` (albo skopiuj `skills/*` do `~/.claude/skills/` ręcznie).

**Bez Claude Code (wypełnij szablon):** skopiuj polski szablon i wpisz odpowiedzi sam.

```bash
curl -O https://raw.githubusercontent.com/nocodework/ai-context-kit/main/templates/company-context.template.pl.md
```

W [`examples/`](examples) są wypełnione przykłady (po angielsku i polsku) — można skopiować strukturę.

## Użyj kontekstu w każdym narzędziu AI

Masz jeden plik Markdown. Oto gdzie go wstawić, żeby AI faktycznie go używało. (Nazwy menu się zmieniają; idea zawsze ta sama — „instrukcje / wiedza / pliki projektu / reguły”.)

**Uniwersalnie (działa wszędzie):** wklej treść pliku na początku czatu albo załącz plik `.md`. Proste, zawsze działa.

**ChatGPT**
- *Projects:* utwórz Projekt → otwórz → **Instructions** i wklej kontekst, albo dodaj `.md` jako **plik** projektu. Każdy czat w tym projekcie go używa.
- *Custom GPT:* Configure → **Instructions** (wklej) lub **Knowledge** (wgraj `.md`). Jeśli GPT jest udostępniony publicznie, traktuj Knowledge jako jawne — użytkownicy potrafią wyciągnąć te pliki, więc nazwy klientów i know-how sprzedażowe trzymaj w prywatnych Projects.

**Claude**
- *Projects:* utwórz Projekt → **Project knowledge** → dodaj `.md` (albo wklej w instrukcje projektu). Współdzielony przez wszystkie czaty w projekcie.
- *Claude Code:* wrzuć do **`CLAUDE.md`** w katalogu repo (albo `~/.claude/CLAUDE.md` dla wszystkich projektów). Ładuje się automatycznie co sesję — bez wklejania.

**Gemini**
- *Umiejętności:* Dostosuj → **Umiejętności** → utwórz umiejętność → wklej kontekst w jej **instrukcje**, a w opisie napisz, kiedy ma działać. Gemini użyje jej, gdy będzie pasować do rozmowy, albo wywołasz ją po nazwie. Możesz też załączyć `.md` w zwykłym czacie.
- Umiejętności zastępują Gemy: na osobistych kontach Google Gemy znikają 17 grudnia 2026, a na kontach Workspace w marcu 2027 ([Pomoc Google](https://support.google.com/gemini/answer/18560919?hl=pl)).

**Cursor / edytory AI**
- Zapisz jako **`.cursor/rules/context.mdc`** z `alwaysApply: true` we frontmatterze — treść Markdown zostaje bez zmian. (`.cursorrules` wciąż działa, ale to podejście legacy.)

**Agentowe CLI (Codex, Gemini CLI, GitHub Copilot)**
- Ten sam plik, inna nazwa: **`AGENTS.md`** w katalogu głównym repo (czytany przez Codexa, Cursora i coraz więcej narzędzi), **`GEMINI.md`** dla Gemini CLI, **`.github/copilot-instructions.md`** dla GitHub Copilot.

**Utrzymuj aktualność:** trzymaj plik w repo lub notatce, aktualizuj przy zmianach i wklejaj/wgrywaj nową wersję. Nieaktualny kontekst jest gorszy niż żaden.

## Co zawiera każdy kontekst

**personal-context** — tożsamość i rola, krótkie tło i ekspertyza, co robisz na co dzień, jak lubisz pracować i decydować, styl komunikacji i głos, cele oraz jak AI ma Ci pomagać (formaty odpowiedzi, co robić zawsze, a czego nigdy).

**company-context** — co firma robi w jednym zdaniu, oferta i wyróżniki, idealny klient i realne przykłady, kluczowe persony (kto kupuje, kto używa, ich bóle), pozycjonowanie i komunikacja, głos marki (słowa do używania/unikania), zespół oraz najczęstsze pytania klientów z odpowiedziami.

Pełne listy pól: [`templates/`](templates).

## Całość w jednym obrazku

<div align="center">
<img src="docs/context-poster.pl.png" width="560" alt="Czego AI potrzebuje, żeby dobrze działać — problem, dwa pliki kontekstu i jak zbudować w 15 minut">
</div>

## Część open source NoCodeWork

ai-context-kit to jedno z kilku otwartych, samowystarczalnych narzędzi, które robimy w [NoCodeWork](https://nocodework.io):

- **[ai-context-kit](https://github.com/nocodework/ai-context-kit)** — daj dowolnemu narzędziu AI trwały kontekst o Tobie i o firmie *(jesteś tutaj)*
- **[ai-adoption-kit](https://github.com/nocodework/ai-adoption-kit)** — wdrożenie AI w firmie w 90 dni: plan wdrożenia, mapa procesów i polityka AI z krótkiego wywiadu. Najlepiej działa z kontekstem firmy z tego kitu
- **[growth-os](https://github.com/nocodework/growth-os)** — otwarty Growth OS dla dowolnego agenta AI: audyt SEO, szybkości, GEO i konkurencji, a potem działanie
- **[offline-notes](https://github.com/nocodework/offline-notes)** — edytor Markdown w jednym pliku HTML, zero zapytań sieciowych
- **[offline-whiteboard](https://github.com/nocodework/offline-whiteboard)** — nieskończona tablica, która nigdy nie „dzwoni do domu"
- **[offline-sketch](https://github.com/nocodework/offline-sketch)** — szkicownik czuły na nacisk, w pełni offline

Jedna zasada we wszystkich: Twoje dane zostają Twoje, zero uzależnienia, MIT.

## Współpraca

Issues i PR-y mile widziane — patrz [CONTRIBUTING.md](CONTRIBUTING.md) i [roadmapa](ROADMAP.md). Pierwszy raz? Jest kilka [good first issues](https://github.com/nocodework/ai-context-kit/labels/good%20first%20issue) — przetłumaczenie szablonu albo dodanie nowego typu kontekstu (produkt, projekt, głos marki) to dobry start. Wynik to czysty Markdown, a skille to zwykłe instrukcje; nie ma nic do budowania. Bądźmy w porządku: [Code of Conduct](CODE_OF_CONDUCT.md).

## Licencja

[MIT](LICENSE), [NoCodeWork](https://nocodework.io). Używaj do czego chcesz.

---

<div align="center">

<a href="https://nocodework.io"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/nocodework-logo-white.png"><img src="docs/nocodework-logo.png" alt="NoCodeWork" width="150"></picture></a>

Zrobione przez <a href="https://nocodework.io">NoCodeWork</a> — robimy automatyzację, AI i aplikacje dla firm. **Kontekst bije narzędzia.**

</div>
