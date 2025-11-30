# Analiza Lokat Bankowych i Dashboard Menedżerski

Projekt ma na celu analizę danych dotyczących lokat bankowych i stworzenie **czytelnego dashboardu menedżerskiego** przy użyciu Python (Pandas, Matplotlib, Seaborn) oraz Tableau.

---

## Cel projektu
 
- Analiza zbiory danych, stworzenie prostych, czytelnych wizualizacji w Pythonie.  
- Budowa interaktywnego dashboardu w Tableau do prezentacji wyników dla menedżera.

## Problem biznesowy
Bank realizuje kampanie marketingowe mające na celu sprzedaż lokat terminowych poprzez kontakt telefoniczny z klientami. Klienci banku są zróżnicowani - różnią się wiekiem, zawodem, wykształceniem i zachowaniem. Prowadzi to tez do nieefektywnego wykorzystania zasobów oraz braku stabilnego wzrostu sprzedaży produktów.
Dodatkowo skuteczność działań może być zmienna w czasie (np. między miesiącami lub okresami makroekonomicznymi), co utrudnia optymalne planowanie kampanii i alokację zasobów konsultantów.

## Cel biznesowy
Celem banku jest zwiększenie efektywności kampanii marketingowych lokat terminowych poprzez lepsze dopasowanie działań do profilu klientów, właściwe wykorzystanie zasobów konsultantów oraz uwzględnienie zmienności skuteczności kampanii w różnych okresach czasu i warunkach makroekonomicznych.

## Cele które ma realizować pulpit menedżerski:
Pulpit menedżerski ma na celu wsparcie procesu decyzyjnego w obszarze planowania i realizacji kampanii telefonicznej promującej lokaty terminowe.
Ułatwienie pracy kierownikom poprzez wizualizację zależności pomiędzy zmiennymi (np. wpływ wieku i długości rozmowy na skuteczność), szybkim poglądem na główne KPI.

---

## Dane

- Źródło: dane uczelniane / przykładowe dane CSV (`dane//bank-additional-full-v2.csv`)  
- Kolumny przykładowe:
  -'age'– wiek klienta 
  -'job' – stanowisko klienta
  -'marital' – stan cywilny
  -'education' – wykształcenie
  -'default' – czy klient ma zaległości kredytowe
  -'housing', loan – status finansowy klienta
  -'contact' – typ kontaktu (telefon, email)
  -'month', 'year', 'aprox_date', 'day_of_week' – data kontaktu, dzień tygodnia, miesiąc, rok
  -'duration'– czas trwania rozmowy
  -'campaign' – numer kampanii
  -'pdays', 'pdays_nominal', 'previous', 'poutcome' – historia kontaktów
  -'y' – wynik rozmowy (założenie lokaty: yes/no)

---

## Narzędzia

- **Python**: Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook  
- **Tableau Desktop / Tableau Public**: dashboard interaktywny  
