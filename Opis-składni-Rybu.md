# Opis składni Rybu

## Zmienne

Zmienne deklarowane są następująco: słowo kluczowe `var`, nazwa zmiennej, znak `:`, typ zmiennej.
Zmienne mogą być zadeklarowane globalnie albo lokalnie w serwerach.

### Typy zmiennych

Obecnie obsługiwane są następujące typy zmiennych:

#### Typ wyliczeniowy enum

Deklarowany jako lista wartości w nawiasach klamrowych np. `{ wartosc1, wartosc2, wartosc3 }`.

Przypisanie konkretnej wartości do zmiennej wymaga użycia dwukropka przed wartością np. `zmienna = :wartosc1` 

#### Typ całkowitoliczbowy integer

Deklarowany jako przedział liczbowy np. `0..5`. Przy deklaracji przedziału można korzystać ze stałych np. `1..N`.


## Serwery

W Rybu, tak jak w Dedanie, występują serwery. Można o nich myśleć jako o klasach, które mają wewnętrzny stan i zapewniają przy jego wykorzystaniu pewne usługi. Przykłady serwerów to semafor, bufor itp.

W deklaracji serwera najpierw występują zmienne a następnie zmiany stanu jakie są obsługiwane przez ten serwer.

Przykładowy kod semafora:

    server semaphore {
        var state : {up, down};

        {v} -> {state = :up}
        {p | state = :up} -> {state = :down}
    }

`var state : {up, down};` Deklaracja zmiennej state jako enum o wartościach `up` albo `down`

`{v} -> {state = :up}` Pod wpływem komunikatu `v` następuje przypisanie do zmiennej state wartości `up` (Uwaga! Użycie wartości pola enum wymaga poprzedzenia ich dwukropkiem -- tak jak w np. Ruby, a więc `state = :up`).

`{p | state = :up} -> {state = :down}` Zmiana wartości state wystąpi w tym przejściu pod wpływem komunikatu `p` tylko jeżeli spełniony jest warunek po znaku `|` czyli czy `state` ma wartość `up`. Jeżeli ten warunek nie jest spełniony to proces wysyłający komunikat -- żądający opuszczenia semafora -- zostanie zawieszony (nie nastąpi zmiana stanu serwera) do czasu, aż warunek będzie spełniony -- wtedy nastąpi zmiana stanu serwera, a proces zostanie odblokowany.

## Instancje serwerów

Instancja serwera jest dla serwera tym czym obiekt dla klasy w programowaniu obiektowym.

Instancje deklarowane są podobnie jak zmienne, ale nie podaje się ich typu po dwukropku, zamiast tego przypisuje się im serwer z nawiasami okrągłymi, a w nawiasach klamrowych należy podać wartości początkowe wszystkich zmiennych danego serwera (w kolejności deklaracji w serwerze). 

    var instancja = serwer() {zmienna1 = :wartosc1, zmienna2 = 2};

## Procesy