# Baza win i potraw

Relacyjna baza danych do dobierania win do potraw i potraw do win. Całość jest w języku polskim.

> **Uwaga: projekt w trakcie weryfikacji.**
> Dane nie zostały jeszcze w pełni sprawdzone. Opisy win, pochodzenie, ciekawostki i dopasowania mogą zawierać błędy. Traktuj je jako punkt wyjścia, a nie źródło fachowe.

## Zawartość

- 80 win z typem, słodyczą, pochodzeniem, opisem smaku i ciekawostkami
- 100 potraw z uzasadnieniem doboru i wskazówką
- 541 dopasowań, w tym jeden najlepszy wybór dla każdej potrawy

## Dostępne formaty

- **Baza danych:** relacyjna baza z gotowymi kwerendami w Microsoft Access
- **Excel:** te same dane w dwóch arkuszach, „Wina” i „Potrawy i wina”
- **PDF:** arkusze wyeksportowane z Excela, wygodne do przeglądania i druku

Plik ZIP zawiera dokładnie te same pliki co zwykły folder. Jest dla wygody, żeby można było pobrać wszystko naraz.

## Struktura bazy

| Tabela | Opis | Kolumny |
|---|---|---|
| `typy_win` | rodzaje win, np. białe lekkie, czerwone pełne | `id`, `nazwa` |
| `wina` | lista win | `id`, `nazwa`, `typ_id`, `slodycz`, `pochodzenie`, `smak`, `ciekawostki` |
| `potrawy` | lista potraw | `id`, `nazwa`, `dlaczego_dziala`, `wskazowka` |
| `dopasowania` | połączenia potraw z winami | `potrawa_id`, `wino_id`, `rodzaj` |

Relacje:

- `typy_win` 1 → ∞ `wina`
- `wina` 1 → ∞ `dopasowania`
- `potrawy` 1 → ∞ `dopasowania`

Kolumna `rodzaj` przyjmuje wartość `najlepszy wybór` albo `inne pasujące`.

Kolumna `slodycz` przyjmuje jedną z wartości:

- `wytrawne`
- `zwykle wytrawne, bywa słodsze`
- `półwytrawne`
- `od wytrawnego do słodkiego`
- `słodkie`
- `bardzo słodkie`

Określenia lekkie, średnie i pełne w typie wina opisują jego ciężar, a nie słodycz.

## Jak korzystać w Microsoft Access

W bazie są dwie gotowe kwerendy, więc nie trzeba pisać żadnego kodu:

| Kwerenda | Co wpisujesz | Co dostajesz |
|---|---|---|
| `wina do potrawy` | nazwę potrawy, np. `kaczka` | pasujące wina z oznaczonym najlepszym wyborem |
| `potrawy do wina` | nazwę wina, np. `riesling` | potrawy, do których pasuje to wino |

1. Otwórz bazę w Accessie.
2. Kliknij dwukrotnie wybraną kwerendę na liście po lewej stronie.
3. Wpisz nazwę potrawy lub wina i kliknij **OK**.

Wystarczy fragment nazwy, np. `kacz` zamiast `kaczka`. Wielkość liter nie ma znaczenia.

## Przykładowe zapytania (SQLite)

Wina do potrawy:

```sql
SELECT p.nazwa AS potrawa, w.nazwa AS wino, d.rodzaj, t.nazwa AS typ, w.slodycz, w.smak
FROM dopasowania AS d
JOIN potrawy AS p ON d.potrawa_id = p.id
JOIN wina AS w ON d.wino_id = w.id
JOIN typy_win AS t ON w.typ_id = t.id
WHERE p.nazwa LIKE '%Kaczka%'
ORDER BY p.nazwa, d.rodzaj DESC, w.nazwa;
```

Potrawy do wina:

```sql
SELECT w.nazwa AS wino, w.slodycz, p.nazwa AS potrawa, d.rodzaj
FROM dopasowania AS d
JOIN potrawy AS p ON d.potrawa_id = p.id
JOIN wina AS w ON d.wino_id = w.id
WHERE w.nazwa LIKE '%Riesling%'
ORDER BY w.nazwa, d.rodzaj DESC, p.nazwa;
```

Żeby zobaczyć tylko wina wytrawne, dopisz do warunku `WHERE`: `AND w.slodycz = 'wytrawne'`.

W Microsoft Access zamiast `%` użyj `*`, zamiast `JOIN` wpisz `INNER JOIN`, a kolejne złączenia ujmij w nawiasy.

## Do zrobienia

- [ ] sprawdzić opisy, słodycz i pochodzenie win
- [ ] zweryfikować dopasowania win do potraw
- [ ] uzupełnić źródła

## Zgłaszanie błędów

Jeśli zauważysz błąd lub masz propozycję wina albo potrawy, utwórz zgłoszenie w zakładce **Issues**.
