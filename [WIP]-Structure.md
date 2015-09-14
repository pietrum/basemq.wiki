# Role

### Client

Nie interesuje go kto będzie odbiorcą jego zapytania.

### Broker

Pilnuje i dokładnie wie komu musi odesłać odpowiedź na dane żądanie.

### Worker

# Module

### Conection

* **address** - pełny adres z którym ma zostać nawiązane połączenie po sockecie
* **approach** - zdefiniowanie sposobu komunikacji
  * `Connection.CONNECT`
  * `Connection.BIND`
* **socket**
  * `Connection.REQ` - możliwość wysyłania dowolnej liczby zapytać i oczekiwanie na odpowiedzi (odpowiedź jest opcjonalno, może być, ale nie musi)
  * `Connection.REQ_SYNC` - możliwość wysłania tylko jednego zapytania. Każde kolejne będzie czekało w kolejce do wysłania. Dopiero po uzyskaniu odpowiedzi na pierwsze.
  * `Connection.REP` - możliwość wysłania dowolnej liczby zapytać do z góry zdefiniowanego odbiorcy (odpowiedź jest opcjonalno, może być, ale nie musi)
  * `Connection.REP_SYNC` - możliwość odpowiedania tylko w przypadku otrzymania zapytania, nie może sam wysłać odpowiedzi, przetwarza tylko i wyłącznie jedno zapytania w danej chwili. Do momentu kiedy nie odeśle odpowiedzi nie dostanie nowego złoszenia.
  * **more connection type time soon**

### Heartbeat

**work in progress**

### Load Balancer

**work in progress**
