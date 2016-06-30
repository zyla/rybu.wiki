# Tips & Tricks

## Minimalizuj liczbę stanów

Ze względu na zasadę działania model checkerów, ważne jest, żeby tworzyć model z jak najmniejszą liczbą stanów. 
Mniejszy model szybciej będzie zweryfikowany.

Jeżeli zdefiniujesz serwer, który ma dwie zmienne stanu o wartościach od 0 do 9, otrzymasz model, który ma 100 stanów:

    server X {
        var A : 0..9;
        var B : 0..9;
    }

### Zamień bufor cykliczny na wektor

Proponujemy jedną zmianę, która znacząco zmniejszy ilość stanów w modelu -- zamień bufor cykliczny na wektor.

    const SIZE = 5;

    server Buf {
        var data : {A, B}[SIZE];
        var count : 0..SIZE;

        { put_A | count < SIZE } -> { data[count] = :A, count = count + 1 }
        --{ put_A | count = SIZE } -> ASSERTION_FAILED

        { put_B | count < SIZE } -> { data[count] = :B, count = count + 1 }
        --{ put_B | count = SIZE } -> ASSERTION_FAILED

        { get | count > 0} -> { data[0]; data = data[1..(SIZE-1)] + [:A] }
        --{ get | count = 0 } -> ASSERTION_FAILED
    }

Dzięki temu eliminujesz zmienne stanu (np. head i tail), które byłyby niezbędne w buforze cyklicznym.

(Przejścia z ASSERTION_FAILED są zakomentowane, gdyż jeszcze nie ma ich obsługi w Rybu -- patrz [#1](/zyla/rybu/issues/2) )