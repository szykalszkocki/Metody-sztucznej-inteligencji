# Laboratorium 2. Plan lokalnego prototypu rozpoznawania spamu

[Repozytorium na GitHubie](https://github.com/szykalszkocki/Metody-sztucznej-inteligencji)

## 1. Cel i zakres

Prototyp otrzymuje temat i treść wiadomości e-mail jako tekst, a zwraca kategorię `spam` albo `ham` (zwykła poczta). Ma pomagać w oznaczaniu podejrzanych wiadomości. Działa lokalnie, bez połączenia ze skrzynką i bez usuwania poczty.

## 2. Wybrane podejście i uzasadnienie

Pliki należy odczytać parserem CSV, ponieważ treść wiadomości może zawierać przecinki i nowe linie. Kontrola 240 rekordów nie wykazała braków ani duplikatów. Zachowujemy oryginalne pliki i podział. Pole `text` będzie wejściem klasyfikatora, `label` posłuży do uczenia i oceny, a `message_id` pozwoli powiązać przewidywanie z wiadomością. [Opis danych](data/README.md)

Wybieramy **zliczenia pojedynczych słów i wielomianowy naiwny Bayes**. Wektor zliczeń zachowuje częstość słów, a pomija ich kolejność. Klasyfikator wykorzystuje zliczenia do oszacowania, które słowa są typowe dla każdej kategorii. To prosta reprezentacja dla 180 przykładów uczących.

Alternatywa, **TF‑IDF z regresją logistyczną**, waży słowa także według ich powszechności w zbiorze. We wstępnej próbie na tej samej walidacji naiwny Bayes wykrył 20 z 20 spamów przy jednym fałszywym alarmie, a regresja wykryła 14 z 20 przy zerze fałszywych alarmów. Wynik uzasadnia wybór Bayesa jako punktu wyjścia, gdy zależy nam na wykrywaniu spamu. Próba porównywała całe pary reprezentacji i klasyfikatorów.

## 3. Kroki i zależności

1. **Wczytać dane.** Z `train.csv` i `validation.csv` pobrać teksty, etykiety i identyfikatory. Zachować dwa osobne zbiory z przypisaniami wiadomości.
2. **Przygotować reprezentację i nauczyć model.** Zbudować słownik na `train.csv`, zamienić teksty uczące na wektory zliczeń i dopasować model z użyciem etykiet treningowych. Zachować słownik, reguły zliczania, parametry modelu i próg decyzji.
3. **Sklasyfikować i ocenić.** Użyć zapisanego słownika i modelu do klasyfikacji tekstów z `validation.csv` oraz późniejszych wiadomości. Dla walidacji zapisać przewidywania z `message_id`, następnie dopasować do nich etykiety i obliczyć miary.

## 4. Planowana ocena

Na 60 wiadomościach z `validation.csv` (20 `spam`, 40 `ham`) porównamy przewidywania z etykietami. Z macierzy pomyłek odczytamy, ile spamów przepuszczono i ile zwykłych wiadomości błędnie oznaczono jako `spam`. **Czułość** pokaże, jaką część rzeczywistego spamu wykryto, a **precyzja** — jaka część alarmów była trafna. Jako podsumowanie podamy również **F1 dla spamu**, które uwzględnia obie miary.

W powtórnej ocenie na nowym, niezależnym zbiorze z etykietami sprawdzimy **naiwny Bayes z oboma progami** oraz **TF‑IDF z regresją logistyczną**. TF‑IDF i regresję również dopasujemy wyłącznie na `train.csv`. Dla każdego wariantu osobno obliczymy precyzję, czułość i liczbę błędów obu typów na tych samych nowych wiadomościach.

## 5. Niewiadome i możliwe korekty

- **Próg decyzji.** Po obejrzeniu wyników walidacji znaleźliśmy wyższy próg, który usunął jeden fałszywy alarm i wciąż wykrywał 20 z 20 spamów. Przyjmiemy wyższy próg, jeśli w powtórnej ocenie poprawi precyzję przy zachowaniu czułości wariantu bazowego.
- **Skuteczność na innych wiadomościach.** Dane są małe, historyczne i obejmują wiadomości z jedną częścią tekstową. Na większej, nowszej próbce z trudniejszymi przykładami `ham` sprawdzimy oba rodzaje błędów. Jeśli część spamu będzie przeoczona przez nietypową pisownię, porównamy zliczenia słów ze zliczeniami krótkich fragmentów znaków.

Aplikacja agenta — Codex (GPT‑6.2 Sol; Tryb: Wysoki).
Link:https://github.com/szykalszkocki/Metody-sztucznej-inteligencji/commit/58e0945f728430064db0e8a3616276383f442d12
