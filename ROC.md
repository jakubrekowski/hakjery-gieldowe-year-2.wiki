Klasa obliczająca wskaźnik ROC na podstawie danych z [`ReadData.getQuotation(isin)`](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/wiki/ReadData#getquotationstring-isin).
[Kod źródłowy](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/blob/master/src/ROC.java).

## Funkcje
### `runRSI(String isin)`
Funkcja ta na podstawie podanego w argumencie numeru ISIN, Wywołuje funkcję uruchomiającą timer.   

[Kod źródłowy](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/wiki/ReadData).

### `TimerRun.run()`
Funkcja wywoływana w częstotliwości określonej w [`runRSI()`](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/wiki/RSI#runrsistring-isin).

#### Sposób działania 
Tworzony jest objekt `data` będący dzieckiem klasy `ReadData`. Następnie wszystkie wartości tablicy `numberOfHistoricalSessions`, przepisuje o jeden indeks do góry, po czym zaspisuje wartość podawaną przez [`ReadData.getQuotation(isin)`](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/wiki/ReadData#getquotationstring-isin). Tworzone są zmienne typu `double`: `ROCValue` równym `0` i `ROCRest` równym `1`. W pętli wykonywującej się `numberOfHistoricalSessions` razy, sprawdzany jest wzrost i spadek. W pentlu wszystkie zapisane w tablicy `vecQuotation` mnożone sią przez siebie i zapisywane są do zmiennej `ROCRest`. Wartość `ROCValue` obliczana jest poprzez różnicę `vecQuotation[0]` i `ROCRest`. Pental wykonywująca się `2` razy zmienia indeks wszystkich zmiennych z tablicy `vecROC` o `1` w górę. Dla `vecROC[0]` przypisywana jest wartość `ROCValue`. Na koniec na podstawie interpretacji [wskaźnika ROC](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/wiki/Wska%C5%BAniki#roc) do zmiennej `decision` zapisuje się decyzja - `-1` dla sprzedarzy, `0` dla wstrzymania się i `1` dla kupna.

[Kod źródłowy](https://github.com/jakubrekowski/hakjery-gieldowe-year-2/blob/master/src/ROC.java#L18).