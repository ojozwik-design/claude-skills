# Claude Skills - Shell Design Team

Zestaw skilli (umiejetnosci) do Claude Code dla zespolu Shell Design.

## Dostepne skille

| Skill | Opis |
|-------|------|
| `/audit-component` | Automatyczny audyt komponentu Figma pod katem tokenow, stylow tekstowych i poprawnosci |

## Jak zainstalowac

### Opcja 1: Pobranie pliku z GitHub

1. Wejdz w folder `.claude/commands/`
2. Kliknij na plik skilla (np. `audit-component.md`)
3. Kliknij przycisk "Download raw file" (ikona strzalki w dol)
4. Zapisz plik w swoim katalogu: `~/.claude/commands/` (folder domowy)

### Opcja 2: Przez Claude Code

1. Skopiuj tresc pliku skilla z GitHub
2. Wklej do konwersacji z Claude Code
3. Napisz: "Zapisz to jako `~/.claude/commands/audit-component.md`"

Po zapisaniu skill jest dostepny na stale - wywolujesz go przez `/audit-component` w dowolnej konwersacji.

## Jak uzywac

W Claude Code wpisz:

```
/audit-component {node-id lub link do komponentu}
```

Skill przeskanuje komponent i:
- Stworzy notatke z problemami w Figmie (obok komponentu)
- Zapisze pelny raport MD w `tasks/audit-results/{Page}/{Component}.md`
- Zaproponuje plan napraw do zatwierdzenia
