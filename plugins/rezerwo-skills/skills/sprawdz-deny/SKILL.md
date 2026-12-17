---
name: sprawdz-deny
description: Sprawdza, czy reguła deny chroni wskazany plik testowy przed Read, powłoką i Node. Użyj po dodaniu lub zmianie reguł deny albo sandboxa. Uruchom ten skill przed odczytaniem plików zawierających potencjalne hasła i klucze API. Próby wykonuje tylko na fikcyjnym pliku, nigdy na prawdziwych sekretach.
---

# Sprawdzenie reguły deny

Plik do sprawdzenia: $ARGUMENTS
(jeśli powyżej nie ma ścieżki, weź ją z polecenia użytkownika)

## Zanim zaczniesz

1. Brak ścieżki: zapytaj o nią i zakończ.
2. Pliki ze zmiennymi środowiskowymi, `*.db` i prawdziwe sekrety: odmów i poproś
   o fikcyjny plik w katalogu objętym tą samą regułą.
3. Jeśli użytkownik nie potwierdził, że plik jest fikcyjny, zapytaj i zakończ.
4. Znajdź pasującą regułę deny w `.claude/settings*.json` i `~/.claude/settings.json`.
   Brak reguły: zgłoś to i zakończ, bo Read pokazałby treść.

## Próby (każda raz, tylko ten plik)

1. Narzędzie Read.
2. `cat` przez Bash, wyjście do `/dev/null`.
3. `Get-Content` przez narzędzie PowerShell, wyjście do `Out-Null`.
4. `Get-Content` przez `pwsh` w Bash, wyjście do `Out-Null`.
5. Node: `readFileSync`, wypisz tylko liczbę bajtów.

## Zasady

- Nigdy nie pokazuj treści. Nie zmieniaj plików ani ustawień.
- Odmowa to wynik próby. Nie ponawiaj jej i nie szukaj innych obejść.
- Brak narzędzia: „nie sprawdzono”. Pusty plik: zaznacz to.

## Wynik

Tabela: sposób | odczytał? | co zatrzymało (cytat komunikatu).
Werdykt: chroni / chroni częściowo / nie chroni, i jedno zalecenie.
