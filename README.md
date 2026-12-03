# Rarita

Česká denní kvízová hra: na každé zadání napiš správnou odpověď, kterou ostatní nenapíšou. Čím vzácnější odpověď, tím víc bodů.

- 3 hry denně (pro všechny stejné, podle data), každá má 5 zadání, 30 s na odpověď, 2 pokusy.
- Body: běžná 10, obvyklá 25, neobvyklá 50, vzácná 75, unikátní 100.
- Trénink s náhodnými zadáními se nepočítá do statistik.
- Překlepy a chybějící diakritika nevadí; u osob stačí příjmení.

## Spuštění
Otevři `index.html` v prohlížeči (nic se neinstaluje). Statistiky se ukládají do localStorage.

## Úprava otázek
Všechny kategorie jsou v `data.js`. Formát odpovědí: `Název|alias:vzácnost` (1–5), oddělené středníkem.
