![Cristiano Andrade — Projetos e experimentos](./assets/capa.svg)

Oi, eu sou o Cristiano! 👋 Sou desenvolvedor brasileiro e gosto de aprender testando ideias. Às vezes, bastam duas linhas de Java. Outras vezes, preciso abrir espaço na mesa pra uma placa e algumas tags NFC.

## Perguntas que viraram código

### Dá pra guardar um link numa etiqueta?

Dá! Adaptei a biblioteca da Adafruit para usar o leitor PN532 com o Mongoose OS. Com algumas linhas de **C++**, consigo [gravar uma URL numa tag NFC][nfc].

### E se eu tentar pagar a mesma conta duas vezes?

Num experimento em **Go** com o Hyperledger Fabric, a primeira chamada a [`MakePayment`][pagamento] registra a data e marca a conta como paga. Na segunda, a função responde `It was Paid`.

### Como ensinar uma nova operação à calculadora?

Nesse exercício de programação funcional em **Java**, [a calculadora guarda dois números][calculadora]. Quem chama `calc` escolhe a operação. [Nos testes][testes], passo uma função pra somar (`plus`) e outra pra dividir (`divide`).

---

Tem uma ideia de experimento? [Me conta numa issue][ideia].

[nfc]: https://github.com/cristiano-andrade/arduino-adafruit-pn532/blob/94ccb2bf005194cb89573845010e132982bef9f6/src/mgos_arduino_adafruit_pn532.cpp#L69-L79
[pagamento]: https://github.com/cristiano-andrade/hyperledger-chaincode-test/blob/0b0a3c91e845d8dc8ff1827e8f766b4eae39a580/chaincode-test.go#L85-L118
[calculadora]: https://github.com/cristiano-andrade/fp-for-java-developers/blob/2cb84092a0642d6411cefd92f28c6730e9fc10e6/src/main/java/io/cristiano/fp/forjavadevelopers/functions/Calculator.java#L6-L19
[testes]: https://github.com/cristiano-andrade/fp-for-java-developers/blob/2cb84092a0642d6411cefd92f28c6730e9fc10e6/src/test/java/io/cristiano/fp/forjavadevelopers/functions/test/Function2TestCase.java#L12-L48
[ideia]: https://github.com/cristiano-andrade/cristiano-andrade/issues/new
