# Diagram sekwencji UML: plan testu → losowanie → przeliczenie → decyzja

Przykład: test `ab2` (warianty `v0` i `v1`, tag `gtm/01_dwa_warianty.html`), od 2026-09-07 do 2026-10-04. W tym repo zdarzenia w BigQuery tworzy generator danych syntetycznych, w kopii z własnym ruchem przychodzą z GA4. Opis projektu: [README](README.md).

```mermaid
sequenceDiagram
    autonumber
    actor AN as Analityk
    actor AE as AnalyticsEngineer
    actor U as Użytkownik
    participant KP as :KalkulatorPrzedTestem
    participant W as :StronaWWW
    participant G as :GTM
    participant T as :TagAB
    participant C as :Cookies
    participant GA as :GA4
    participant GEN as :Generator
    participant GH as :GitHubActions
    participant D as :dbt
    participant BQ as :BigQuery
    participant PG as :GitHubPages
    participant KA as :KalkulatorPoTescie

    Note over AN,KA: Etap 1: plan testu, ręcznie

    AN->>BQ: uruchom sql/01_przed_testem.sql
    BQ--)AN: ruch, konwertujący, przychód na użytkownika w oknach tygodniowych
    opt liczony jest też wpływ na przychód
        AN->>BQ: uruchom sql/02_przychod_tygodniowy.sql
        BQ--)AN: weekly_revenue, weekly_revenue_median
    end
    AN->>KP: ruch i konwertujący w tygodniu, MDE, ufność, moc
    KP--)AN: użytkownicy na wariant, liczba tygodni

    Note over AN,KA: Etap 2: start testu

    AN-)G: publikacja tagu testu (TEST = ab2) w poniedziałek
    opt ścieżka automatyczna
        AE-)GH: push na main: wiersz ab2 w dbt/seeds/rejestr_testow.csv
        GH->>D: dbt parse
        D--)GH: wynik parse
        opt parse zielony
            GH->>D: dbt build --empty (target ci), dbt test test_type:unit
            D->>BQ: puste tabele w dbt_ci_testy_ab, unit testy
            BQ--)D: wyniki unit testów
            D--)GH: wynik unit testów
            opt unit testy zielone
                GH->>D: dbt build (target prod_ci)
                alt jest manifest ostatniego udanego deployu
                    D->>BQ: zmienione modele i zależne od nich, bez zmienionego stg_ga4__zdarzenia
                else brak manifestu
                    D->>BQ: cały projekt
                end
                BQ--)D: wynik builda
                D--)GH: wynik deployu
            end
        end
        opt repozytorium publiczne
            GH->>D: dbt docs generate --static (dbt-docs.yml)
            D--)GH: static_index.html
            GH-)PG: publikacja dokumentacji dbt
        end
    end

    Note over AN,KA: Etap 3: test trwa, każda wizyta

    U-)W: wejście na stronę testową
    opt analytics_storage = granted
        W-)G: wyzwalacz tagu testu
        G->>T: uruchom gtm/01_dwa_warianty.html
        T->>C: odczytaj ab2
        C--)T: zapisany wariant albo brak
        opt brak cookie albo wartość spoza VARIANTS
            T->>T: wylosuj v0 albo v1, po 50%
            T->>C: zapisz ab2 = v1 na 60 dni
            T-)W: dataLayer.push ab_assign (ab_test = ab2, ab_variant = v1)
            W-)G: ab_assign
            G-)GA: ab_assign (ab_test, ab_variant)
        end
        W-)G: view_item
        G->>C: odczytaj ab2
        C--)G: v1
        G-)GA: view_item, parametr ab2 = v1
        opt użytkownik kupuje
            U-)W: zakup
            W-)G: purchase
            G->>C: odczytaj ab2
            C--)G: v1
            G-)GA: purchase, parametr ab2 = v1, transaction_id, kwota
        end
    end
    GA-)BQ: eksport dzienny events_YYYYMMDD

    Note over AN,KA: Etap 4: przeliczenie wyników, ścieżka automatyczna

    opt ścieżka automatyczna
        alt harmonogram o 3:17 czasu polskiego
            GH->>GH: start dbt-schedule.yml
        else uruchomienie ręczne
            AE-)GH: Run workflow, opcjonalnie full_refresh
        end
        GH->>GH: znajdź ostatni commit z zielonym dbt CI/CD
        alt jest zielony commit
            opt repozytorium na danych syntetycznych
                GH->>GEN: uruchom dane_syntetyczne/generuj_eksport_ga4.sql
                GEN->>BQ: odczytaj ostatni dzień events_*
                BQ--)GEN: data ostatniej tabeli
                GEN->>BQ: utwórz brakujące events_YYYYMMDD do wczoraj
                BQ--)GEN: tabele utworzone
                GEN--)GH: koniec generatora
            end
            GH->>D: dbt build (target prod_ci, bez unit testów)
            D->>BQ: seed i staging: rejestr_testow, stg_ga4__zdarzenia
            BQ--)D: gotowe
            D->>BQ: int_ab__ekspozycje: pierwsza ekspozycja i jej wariant
            BQ--)D: gotowe
            D->>BQ: int_ab__konwersje: zakupy po ekspozycji, zamówienie raz
            BQ--)D: gotowe
            D->>BQ: fct_wyniki_testow_ab: wiersz na test i wariant
            BQ--)D: gotowe
            D->>BQ: testy danych, m.in. konfiguracja testów, komplet dni, SRM
            BQ--)D: wyniki testów danych
            alt żaden test o severity error nie padł
                D--)GH: sukces, alarm SRM tylko jako warn
            else padł test o severity error
                D--)GH: błąd przebiegu
            end
        else brak zielonego commita
            GH->>GH: zakończ przebieg błędem
        end
    end

    Note over AN,KA: Etap 5: po teście, najwcześniej 3 dni po jego końcu

    alt ścieżka automatyczna
        AN->>BQ: odczytaj fct_wyniki_testow_ab, czy_koncowy = true
        BQ--)AN: uzytkownicy, konwertujacy, przychód na wariant
    else ścieżka ręczna
        AN->>BQ: uruchom sql/03_po_tescie_warianty.sql (test_name = ab2)
        alt wszystkie ASSERT spełnione, warianty zgodne z listą
            BQ--)AN: users, converters, przychód na wariant
        else za wcześnie, brak dziennej tabeli albo zła konfiguracja
            BQ--)AN: błąd zapytania
        end
    end
    opt jest wynik na wariant
        AN->>KA: użytkownicy i konwertujący A i B, dane z planu
        KA--)AN: Wdrażaj B, Nie wdrażaj B albo Wstrzymaj decyzję
    end
```
