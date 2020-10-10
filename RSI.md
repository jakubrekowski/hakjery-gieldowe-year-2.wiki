Klasa obliczająca wskaźnik RSI na podstawie danych z [`ReadData.getQuotation(isin)`](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/wiki/ReadData#getquotationstring-isin).
[Kod źródłowy](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/blob/master/src/RSI.java).

## Funkcje
### `runRSI(String isin)`
Funkcja ta na podstawie podanego w argumencie numeru ISIN, Wywołuje funkcję uruchomiającą timer.   

[Kod źródłowy](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/blob/master/src/RSI.java#L11).

### `TimerRun.run()`
Funkcja wywoływana w częstotliwości określonej w [`runRSI()`](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/wiki/RSI#runrsistring-isin).

#### Sposób działania 
Tworzony jest objekt `data` będący dzieckiem klasy `ReadData`. Następnie wszystkie wartości tablicy `numberOfHistoricalSessions`, przepisuje o jeden indeks do góry, po czym zaspisuje wartość podawaną przez [`ReadData.getQuotation(isin)`](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/wiki/ReadData#getquotationstring-isin). Tworzone są zmienne typu `double`: `increases`, `decreases`, `RS`, `RSIValue` oraz typu `int`: `countIncreases` i `countDecreases`, wszystkie o wartościach `0`. W pętli wykonywującej się `numberOfHistoricalSessions` razy, sprawdzany jest wzrost i spadek, po czym zapisywany jest od zmiennych, kolejno: `increases` i `decreases` oraz zwiększane są o `1` zmienne `countIncreases` i `countDecreases` w wprzypadkach wystąpienia wzrostu lub spadku. Kolejnie sprawdzane jest czy `countIncreases` i `countIncreases` są większe niż `0`. Następnie z `increases` i `decreases` oraz `countIncreases` i `countIncreases` obliczana jest średnia wzrostów i spadków, króra zapisywana jest do `increases` i `decreases`. Sprawdzane jest czy `decreases` jest większy niż `0`, kolejnie obliczne jest `RS` ilorazem `increases` i `decreases`. Jeżeli `RS` jest inny niż `-1` obliczane jest `RSIValue`. Na koniec na podstawie interpretacji [wskaźnika RSI](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/wiki/Wska%C5%BAniki#rsi) do zmiennej `decision` zapisuje się decyzja - `-1` dla sprzedarzy, `0` dla wstrzymania się i `1` dla kupna.

[Kod źródłowy](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/blob/master/src/RSI.java#L17).