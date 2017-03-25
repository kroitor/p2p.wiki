Здесь будет собираться категоризированный список статей по разным темам.

- DAG

  - [SPECTRE: Serialization of Proof-of-Work Events, Confirming Transactions via Recursive Election](https://medium.com/@avivzohar/the-spectre-protocol-7dbbebb707b5#.d96jtmgvc) вводная статья про алгоритм консенсуса [SPECTRE](https://eprint.iacr.org/2016/1159.pdf) от его автора. Куда читабельнее чем пейпер. См. также критику там в комментариях, и еще [на реддите](https://www.reddit.com/r/Bitcoin/comments/5jbsny/spectre_a_fast_and_scalable_distributed_ledger/).

  - [Flaws In DAG As A Decentralised Type Of Consensus System](http://www.bitcoinplus.org/content/flaws-dag-decentralised-type-consensus-system.php) про концептуальные проблемы с консенсусом на графах.

- Distributed Consensus

  - [Impossibility of Distributed Consensus with One Faulty Process](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf) классическая работа, где формально доказывается невозможность детерминистического консенсуса в распределённой системе. Т.е. возможен лишь probabilistic consensus, что и представляет из себя и Биткоин, и все подобное ему.

- Elliptic Curves

  - [Elliptic Curve Cryptography: A Gentle Introduction](http://andrea.corbellini.name/2015/05/17/elliptic-curve-cryptography-a-gentle-introduction/) статья с теорией + анимациями, демонстрирующими правила сложения точек на кривых. См. также другие статьи в этом блоге на эту тему.

  - [Bitcoin in a Nutshell: Cryptography](https://habrahabr.ru/post/319868/) статья на Хабре про ECDSA применительно к биткоину.

- Zero knowledge

  - [Fiat-Shamir heuristic](https://en.wikipedia.org/wiki/Fiat%E2%80%93Shamir_heuristic) (wiki) насколько я понял, некий общий алгоритм преобразования интерактивного ZK в неинтерактивный (NIZK). В качестве примера приводится описание протокола для дискретного логарифма.

  - zkSNARK

      - [zkSNARK in a Nutshell](http://chriseth.github.io/notes/articles/zksnarks/zksnarks.pdf) тутор из блога Ethereum
      - [QAP from Zero to Hero](https://medium.com/@VitalikButerin/quadratic-arithmetic-programs-from-zero-to-hero-f6d558cea649) детальный разбор механики QAP от бутерина
      - [vnTinyRAM](https://blog.plan99.net/vntinyram-7b9d5b299097) пост Mike Hearn

- Abstract math

  - [Axiom of Choice: The Programmers Guide](http://www.i-programmer.info/programming/theory/6156-axiom-of-choice-the-programmers-guide-.html) хорошее объяснение сути проблемы с «аксиомой выбора» в математике.

  - [Первая проблема Гильберта: континуум-гипотеза](http://www.mccme.ru/mmmf-lectures/books/books/books.php?book=2&page=2) про бесконечные множества Кантора и доказанную независимость континуум-гипотезы от других аксиом теории множеств (чем-то похоже на историю с аксиомой о параллельных прямых в евклидовой геометрии).

- Логика

  - [Интуиционистская логика](https://en.wikipedia.org/wiki/Intuitionistic_logic) — образованная путём исключения из классической логики «закона исключенного третьего» и «закона двойного отрицания» — таким образом, становятся невозможными неконструктивные доказательства — демонстрирующие наличие чего-либо без демонстрации примера такого объекта. Продукт такого течения мысли в математике как [«конструктивизм»](https://en.wikipedia.org/wiki/Constructivism_(mathematics)).

  - [Параконсистентная логика](https://en.wikipedia.org/wiki/Paraconsistent_logic) в которой допускаются противоречия путём исключения из классической логики принципа «из противоречия следует всё что угодно» (aka [Principle of explosion](https://en.wikipedia.org/wiki/Principle_of_explosion)).

- Квантовая механика

  - [Квантовые шахматы](https://geektimes.ru/post/287024/) квантмех на примере модифицированных шахмат

  - [Мифы физиков о квантовой механике](https://science.d3.ru/mify-fizikov-o-kvantovoi-mekhanike-1328958/?sorting=rating) пост про современный квантмех с точки зрения математика