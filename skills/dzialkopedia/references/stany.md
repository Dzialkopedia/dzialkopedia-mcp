# Stany odpowiedzi (`listing-intel.v1`)

| `state` | Co znaczy | Co powiedzieć użytkownikowi |
|---|---|---|
| `matched` | Ogłoszenie jest w danych Działkopedii; werdykt z ceny i gminy ogłoszenia. | Podaj werdykt, różnicę wobec "Średniej ceny" i do 3 argumentów do rozmowy o cenie. |
| `page_data` | Ocena na podstawie danych podanych przez użytkownika lub odczytanych z ogłoszenia. | Podaj werdykt i wskaż, jaką cenę i powierzchnię przyjęto do obliczeń. |
| `no_price` | Brak ceny (albo pytanie tylko o gminę). | Podaj "Średnią cenę" w gminie; werdyktu nie ma. |
| `no_area` | Brak powierzchni. | Poproś o powierzchnię działki. |
| `needs_gmina` | Nie wiadomo, która gmina; `candidates` może zawierać listę. | Poproś o wybór gminy i wywołaj narzędzie ponownie z `gmina_code`. Gdy lista jest pusta, poproś o gminę, cenę i powierzchnię. |
| `suppressed` | Brak danych dla tego linku. | Powiedz tylko, że Działkopedia nie ma danych o tym ogłoszeniu. Nie zgaduj powodu. |
| `unavailable` | Chwilowy błąd. | Poproś o ponowienie za chwilę. |

Inne narzędzia: `find_parcel` zwraca `ok`, `not_found`, `other_gmina` (działka jest w innej gminie lub innym powiecie) albo `unavailable` (rejestr chwilowo niedostępny); `check_pog` zwraca `ok`, `needs_gmina` albo `no_data`.

Werdykty (`verdict.code` -> ton): `okazja` -> safe, `uczciwa` -> info, `zawyżona` -> caution, `znacznie_zawyżona` -> danger, `brak_danych` -> neutral.

`brak_danych` oznacza, że mamy mniej niż 5 zweryfikowanych transakcji lub brakuje średniej ceny do porównania. Podaj powód wskazany w odpowiedzi narzędzia. Nie mów "brak ryzyka" ani "brak problemów" - mów "brak danych" albo "brak potwierdzenia".

Czas ogłoszenia: "w naszych danych od N dni" (od kiedy obserwujemy ogłoszenie). Brak obniżek: "nie odnotowaliśmy obniżek".
