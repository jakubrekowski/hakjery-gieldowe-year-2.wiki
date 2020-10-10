# ReadData
Klasa pobierająca dane z Giełdy Papierów Wartościowych.
[Kod źródłowy](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/blob/master/src/ReadData.java).

## Funkcje
### ```getQuotation(String isin)```
Funkcja ta na podstawie podanego w argumencie numeru ISIN, zwraca aktualną wartość ceny sprzedarzy papieru wartościowego, pobieraną ze strony gpw.pl.  

#### Sposób działania
Funkcja za pomocą biblioteki JSOUP, pobiera zawartość podstrony gpw.pl zawierającą tabelę w aktualnymi danymi finansowymi spółki, której numer został podany w argumencie ```isin```. Następnie zawartość strony jest konwertowana w objekt DOM i zostaje z niego odczytany element ```td``` o indeksie ```4```, zawierająy cenę sprzedarzy pojedyńczej akcji. Po wykonaniu tych czynności metoda zwraca ową cenę jako typ ```double```.

[Kod źródłowy](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/blob/master/src/ReadData.java#L6).