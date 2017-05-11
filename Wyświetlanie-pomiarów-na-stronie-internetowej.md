[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹

Aktualne pomiary mogą być wyświetlane na dowolnej stronie internetowej poprzez tag <iframe src="">.
Link ma następującą składnię dla:

### dashboardu

`http://127.0.0.1:8001/meter.htm?name=operator;pass=haslo;procedura=Q; `

### pulpitu głównego z wykresami,

`http://127.0.0.1:8001/connection.htm?name=operator;pass=haslo;procedura=Q `

gdzie:

`http://127.0.0.1:8001` to adres internetowy, pod którym pracuje program (IP bądź domena),

`operator` to login użytkownika (obserwatora), 

`haslo` to hasło (autopassword) dla wymienionego operatora

**UWAGA!** nie należy podawać hasła, które wpisuje się przy logowaniu do programu a jedynie tzw. autopassword, który można sprawdzić dla danego użytkownika klikając w programie klikając w **Administration** następnie zaznaczając użytkownika i klikając w **uprawnienia**. 

Przykładowy **autopassword** wygląda następująco: _BFfZfnqkVeKJsSo4XYwLMw==_ . 

Ważne jest również zaznaczenie [v] opcji **remote request** znajdującej się na wysokości autopassword, aby wejście do linku spowodowało wyświetlenie oczekiwanej treści.