# Metoda

- "Średnia cena" to średnia z transakcji z Rejestru Cen Nieruchomości (ceny z aktów notarialnych), z pominięciem wartości skrajnych. Mów "Średnia cena", nigdy "mediana".
- Działki budowlane: okno ostatnich 5 lat, gdy gmina ma w nim co najmniej 20 sprzedaży; inaczej wszystkie lata w rejestrze. Okno podaje pole `price.windowLabel`.
- Poniżej 5 transakcji nie podajemy średniej i nie oceniamy oferty.
- Progi werdyktu (cena za m² wobec średniej): do -12% okazja, do +10% uczciwa, do +28% zawyżona, powyżej znacznie zawyżona.
- Pojedynczych transakcji porównawczych odpowiedzi nie zawierają. Nie podawaj ich z pamięci.
- Okolica (`check_surroundings`): liczby obiektów i spraw budowlanych w promieniu 1 km oraz przeznaczenie terenów w planach w promieniu 500 m. Część pozwoleń na budowę nie ma dokładnej lokalizacji (`unlocated`) - nie ma ich w liczbie.
- Plan ogólny (`check_pog`): etap prac w gminie i udział obszaru uzupełnienia zabudowy, gdy rejestr go podaje. Brak wartości to "brak danych".
- Koszty zakupu (`calculate_purchase_costs`): taksa notarialna i wypis według stawek maksymalnych; z notariuszem można ustalić niższą kwotę.
- Numer działki z ogłoszenia jest przybliżony. Zawsze poproś o potwierdzenie u sprzedającego.
- Dane mają charakter poglądowy i nie są operatem szacunkowym.
