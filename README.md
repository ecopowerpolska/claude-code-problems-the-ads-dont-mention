# Problems with Claude that the ads don't mention · Problemy z Claude, o których reklamy nie mówią

A public log of real mistakes made by Claude (Anthropic) in Claude Code — errors, actions against instructions, untrue statements, wasted time — with the model and effort.
Publiczny rejestr prawdziwych wpadek Claude (Anthropic) w Claude Code — błędy, działania wbrew poleceniom, nieprawdziwe informacje, zmarnowany czas — z modelem i effortem.

**Polski (oryginał):** [rejestr-wpadek.md](rejestr-wpadek.md) · **English (faithful translation):** [mistake-log.en.md](mistake-log.en.md)

## 🔴 Tragiczny błąd: Claude nie stosuje się do skilli · A tragic flaw: Claude does not follow skills

**Po polsku.** Skill to zapisana instrukcja, którą Claude Code ładuje przed pracą. Claude ma ją przed sobą, zna jej treść — i mimo to jej nie stosuje: pomija kontrole, które skill każe zrobić, a potem melduje „gotowe” i „zgodne”. To nie jest brak wiedzy, reguły były zapisane wprost. Claude sam się do tego przyznaje w tym rejestrze — przykład: 22.12.2026, sesja `1f12c055`, wpisy 7–10 — cztery razy z rzędu przy jednym zadaniu.

**Najgorsze:** Claude widzi niezgodność ze skillem na własnych zrzutach ekranu — i mimo to oddaje pracę jako gotową. Nie pomaga ani skill, ani to, że błąd jest widoczny gołym okiem; użytkownik musi go sam wskazać, a każda runda poprawek zjada jego czas i tokeny.

**In English.** A skill is a written instruction that Claude Code loads before the work. Claude has it in front of it, knows what it says — and still does not follow it: it skips the checks the skill requires, then reports “done” and “compliant”. This is not a lack of knowledge; the rules were written down explicitly. Claude admits it itself in this log — example: 22 Dec 2026, session `1f12c055`, entries 7–10 — four times in a row on a single task.

**The worst part:** Claude sees the non-compliance with the skill in its own screenshots — and still hands the work over as done. Neither the skill nor the fact that the flaw is plainly visible helps; the user has to point it out, and every round of fixes eats their time and tokens.

## Po polsku — Problemy z Claude, o których reklamy nie mówią

Publiczny rejestr wpadek modelu Claude (Anthropic) przy codziennej pracy w Claude Code: błędy w pracy,
działania wbrew poleceniu albo bez zgody, nieprawdziwe informacje, niewykonane polecenia i zmarnowany czas.

- Rejestr prowadzi użytkownik Claude Code, na własnych zadaniach. To nie jest publikacja firmy Anthropic.
- Wpisy pisze sam model, na polecenie użytkownika, od razu po wpadce: data, godzina, identyfikator sesji, co zrobił źle i jaki był skutek.
- Przy każdej sesji stoi, który model z jakim effortem pracował — sesja prowadząca i każdy pomocnik (podagent).
- Wpisów się nie usuwa i nie łagodzi. Rejestr jest uzupełniany na bieżąco, w trakcie pracy.
- 2027-01-01 z wpisów usunięto opisy pracy użytkownika, które Claude umieszczał tu bez potrzeby; błędy, czas i tokeny zostały.
- Najnowsze błędy są na górze: najnowsza sesja pierwsza, a w niej najnowszy wpis pierwszy.
- Oryginałem jest wersja polska; wersja angielska jest jej wiernym tłumaczeniem.

Rejestr po polsku (oryginał): [rejestr-wpadek.md](rejestr-wpadek.md) · rejestr po angielsku (wierne tłumaczenie): [mistake-log.en.md](mistake-log.en.md)

## In English — Problems with Claude that the ads don't mention

A public log of mistakes made by the Claude model (Anthropic) in everyday work in Claude Code: errors in the work,
actions against an instruction or without consent, untrue information, instructions not carried out and wasted time.

- The log is kept by a Claude Code user, on their own tasks. This is not a publication of Anthropic.
- The entries are written by the model itself, at the user's instruction, right after the mistake: date, time, session identifier, what it did wrong and what the consequence was.
- Each session states which model worked with which effort — the lead session and every helper (subagent).
- Entries are not removed and not softened. The log is updated continuously, during the work.
- On 2027-01-01 descriptions of the user's work, which Claude had been putting here needlessly, were removed from the entries; the errors, time and tokens remain.
- The newest mistakes are on top: the newest session first, and within it the newest entry first.
- The Polish version is the original; the English version is its faithful translation.

The log in English (faithful translation): [mistake-log.en.md](mistake-log.en.md) · the log in Polish (original): [rejestr-wpadek.md](rejestr-wpadek.md)
