# 🚗 Auto-Firma Maksa

Aplikacja do nauki **dodawania i odejmowania** dla Maksymiliana (8 lat).
Maks prowadzi w niej własną firmę samochodową: przyjmuje zlecenia, liczy auta
na parkingu, zarabia pieniądze i kupuje nowe samochody do swojej floty.

## Jak uruchomić (Mac mini / MacBook)

1. Pobierz plik `index.html` (lub cały folder) na komputer.
2. Kliknij dwukrotnie `index.html` — otworzy się w Safari/Chrome.
3. To wszystko. **Nie potrzeba internetu** ani instalowania czegokolwiek —
   aplikacja działa w całości offline, a postępy zapisują się same
   w przeglądarce.

### 🔊 Czytanie na głos

Aplikacja czyta po polsku treść zadań, pochwały i liczenie — używa
polskiego głosu wbudowanego w macOS (np. „Zosia"), bez internetu.
Lektor automatycznie czyta każde nowe zlecenie; przycisk
**„🔊 Przeczytaj polecenie"** powtarza je w każdej chwili, a przy
**„👆 Policz ze mną"** lektor liczy auta razem z numerkami.
Czytanie można wyłączyć w Ustawieniach (⚙️).

Jeśli głos nie brzmi po polsku, dodaj polski głos w ustawieniach macOS:
*Ustawienia systemowe → Dostępność → Zawartość mówiona → Głos systemowy →
Zarządzaj głosami → Polski*.

## Dlaczego to uczy *rozumienia*, a nie tylko wyników

Maks nie widzi sensu w abstrakcyjnych cyferkach — dlatego tutaj **każde
działanie coś znaczy**:

- **Dodawanie** = do firmy przyjeżdżają nowe auta. Widać, jak wjeżdżają na
  parking, jedno po drugim. Auta „stare" i „nowe" są różnego typu, więc
  składniki równania (np. 4 + 2) widać jako dwie grupy.
- **Odejmowanie** = klient kupuje auta albo wyjeżdżają w trasę. Auta naprawdę
  znikają z parkingu i widać je niżej, na drodze — więc „odjąć" znaczy
  „odjechały".
- Obok sceny zawsze widnieje zapis matematyczny (`4 + 2 = ?`), więc Maks
  łączy konkretną sytuację z symbolami.
- Auta stoją w **grupach po 5** — łatwiej je policzyć i naturalnie uczy to
  liczenia piątkami.
- Przycisk **„👆 Policz ze mną"** — nad autami po kolei pojawiają się numerki
  1, 2, 3… gdy trzeba pomóc.
- **Pieniądze też uczą**: za zlecenia Maks zarabia złotówki, a w „Salonie aut"
  kupuje samochody — przy zakupie widać odejmowanie na prawdziwych pieniądzach
  (np. `120 zł − 50 zł = 70 zł`).

## Bezpieczeństwo — epilepsja

Aplikacja została zaprojektowana z myślą o padaczce fotogennej:

- **nic nie miga, nie błyska i nie pulsuje** — żadnych stroboskopów,
  szybkich zmian kolorów ani ostrych kontrastów,
- wszystkie ruchy są **powolne i łagodne** (wjazd auta trwa ponad sekundę),
- kolory są stonowane, pastelowe,
- w **Ustawieniach (⚙️)** można całkowicie wyłączyć animacje — wtedy nic
  się nie rusza,
- aplikacja respektuje też systemowe ustawienie macOS
  „Ogranicz ruch" (Reduce Motion).

## Poziomy nauki

| Poziom | Zakres | Firma Maksa |
|---|---|---|
| 1 | Dodawanie do 5 | Mały Garaż |
| 2 | Dodawanie do 10 | Warsztat Maksa |
| 3 | Odejmowanie do 10 | Auto Salon Maks |
| 4 | Dodawanie i odejmowanie do 10 | Firma Transportowa Maks |
| 5 | Dodawanie i odejmowanie do 20 | Auto-Imperium Maksymiliana |

Po 10 poprawnych zleceniach firma awansuje na kolejny poziom.
Gdy odpowiedź jest błędna, aplikacja **nie karci** — proponuje wspólne
policzenie aut, a po drugiej próbie łagodnie pokazuje wynik.

## Dla rodzica (⚙️ Ustawienia)

- wybór poziomu ręcznie (gdyby coś było za łatwe / za trudne),
- włączanie/wyłączanie cichych dźwięków,
- włączanie/wyłączanie animacji,
- reset postępów.

Miłej zabawy, Prezesie Maksymilianie! 🏁
