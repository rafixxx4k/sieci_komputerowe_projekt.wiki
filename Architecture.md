# Model komunikacji client server

Ten plik zawiera sposób komunikacji client - server podczas gry.

## Komunikacja client -> server:

- logowanie się do gry [18 bajty]
   1. numer pokoju [4 bajty]
   2. nazwa [14 bitów] (w przypadku krótszej nazwy dopełnione spacjami)
- wzięcie totemu [1 bajt]
   - wysłanie pojedynczego znaku 't'
- odsłonięcie swojej karty [1 bajt]
   - jeden znak 'c'

## Komunikacja server -> client:

- odpowiedź servera na logowanie [1 bajt]
   - 0 jeśli nastąpił błąd (pokój jest pełen)
   - 1-7 pozycja gracza na planszy
- stan gry [150 bajtów]
   1. wyniku gry [1 bajt]
      - 0 - gra w toku
      - 1-7 - wygrał dany gracz
   2. ilość graczy [1 bajt] (liczba 1-7)
   3. kogo ruch [1 bajt] (liczba 1-7)
   4. dla każdego gracza (7 razy)
      - nazwa gracza [14 bajtów] (dopełnione spacjami)
      - liczba kart zakrytych [2 bajty]
      - liczba kart odkrytych [2 bajty]
      - numer karty na wierzchu [2 bajty]
      - komunikat [1 bajt]:
        - 0 - brak komunikatu
        - 1 - udało się wyrwać totem
        - 2 - ktoś wyrwał ci totem
        - 3 - niestety to nie te same karty
