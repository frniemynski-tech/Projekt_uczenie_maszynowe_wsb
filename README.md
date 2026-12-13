# Szacowanie cen mieszkań w Polsce (Projekt zespołowy — Uczenie maszynowe)

Projekt realizowany w ramach przedmiotu **Uczenie maszynowe**.

* **Temat projektu:** Nr 4 — Szacowanie cen mieszkań (zadanie regresji)
* **Autorzy:**
  * Franciszek Niemyński (nr albumu: 90145)

---

## 1. Cel projektu i zastosowanie
Celem projektu jest budowa modelu uczenia maszynowego przewidującego cenę ofertową mieszkania w polskich złotych (**zł**) na podstawie jego parametrów fizycznych oraz lokalizacji (m.in. powierzchnia w $\text{m}^2$, liczba pokoi, miasto, piętro, rok budowy, odległość od centrum oraz udogodnienia). Model ma stanowić obiektywny punkt odniesienia przy wycenie nieruchomości dla kupujących i sprzedających.

---

## 2. Źródło danych i główne ustalenia z audytu
* **Zbiór danych:** *Apartment Prices in Poland* (`apartments_pl_2023_08.csv.zip`)
* **Autor zbioru:** Krzysztof Jamroz ([Kaggle](https://www.kaggle.com/datasets/krzysztofjamroz/apartment-prices-in-poland))
* **Opis:** Zanonimizowane oferty sprzedaży mieszkań w 15 największych polskich miastach z sierpnia 2023 roku.
* **Kluczowe kroki czyszczenia:**
  * Pierwotny rozmiar zbioru: **18 905** rekordów i **28** kolumn (brak pustych wartości w zmiennej docelowej `price`).
  * Usunięto losowy identyfikator `id` oraz odfiltrowano **200** zduplikowanych ogłoszeń (pozostało **18 705** unikalnych ofert), aby zapobiec wyciekowi informacji między treningiem a walidacją/testem.
  * Usunięto kolumnę `condition` ze względu na ponad 75% brakujących danych.

---

## 3. Podział danych, przetwarzanie i model bazowy (Zjazd 2)
* **Podział zbioru (`random_state=42`):**
  * Zbiór treningowy: **60%** (11 223 rekordy)
  * Zbiór walidacyjny: **20%** (3 741 rekordów)
  * Zbiór testowy: **20%** (3 741 rekordów — odłożony do końcowej oceny)
* **Przetwarzanie (`ColumnTransformer` uczony wyłącznie na treningu):**
  * Cechy liczbowe: uzupełnienie braków medianą (`SimpleImputer`) + standaryzacja (`StandardScaler`).
  * Cechy kategoryczne: uzupełnienie braków najczęstszą wartością + kodowanie `OneHotEncoder(handle_unknown="ignore")` (łącznie 48 cech po przetworzeniu).
* **Model bazowy (`DummyRegressor(strategy="mean")`):**
  * Stała przewidywana cena (średnia z treningu): **690 842,70 PLN**
  * Wynik na zbiorze walidacyjnym: **MAE = 255 542,84 PLN** | **RMSE = 349 656,55 PLN**

---

## 4. Struktura repozytorium
* `projekt_zjazd1.ipynb` — wczytanie danych, audyt jakości oraz eksploracyjna analiza danych (EDA).
* `projekt_zjazd2.ipynb` — czyszczenie danych, podział 60/20/20, budowa pipeline'u przetwarzania oraz ewaluacja modelu bazowego.
* `apartments_pl_2023_08.csv.zip` — oryginalny plik danych.
* `audyt.csv`, `podzial.csv`, `wynik_bazowy.csv` — pliki wynikowe wygenerowane przez kod.
* `wykres_zjazd1.png`, `blad_bazowy_walidacja.png` — wygenerowane wizualizacje rozkładu cen oraz błędów bazy.
* `UM_Merito_Karta_pracy_01...docx`, `UM_Merito_Karta_pracy_02...docx` — uzupełnione karty pracy ze zjazdów.

---

## 5. Jak uruchomić projekt
1. Otwórz wybrany notatnik (`.ipynb`) bezpośrednio w Google Colab (przycisk **Open in Colab** na górze pliku) lub lokalnie w środowisku Jupyter.
2. Wymagane biblioteki (Python 3.13):
