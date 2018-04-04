## Proof Of Concept
Parseur comprenant :
- numero de ligne et colone.
- commentaire.

| N | Solution      | Rust's version | Type                            |
| - | ------------- | -------------- | ------------------------------- |
| 1 | Flex/C, link  | stable         | lexical analysis                |
| 2 | nom           | stable         | parser combinators              |
| 3 | Lalrpop       | stable         | parser generator/LR             |
| 4 | pest          | stable         | parsing expression grammar/PEG  |
| 5 | RustLex       | nightly        | Lexical analysers generator     |

* kevinmehall@rust-peg/PEG -- pas de support des commentaires, voir issue [178](https://github.com/kevinmehall/rust-peg/issues/178) 
* ragel -- exclue de la liste pour cette raison : http://www.colm.net/news/2016/07/31/ragel-target-langs.html

## Option
### Flex/C link vs RustLex
doy/vt100-rust tout comme telamon-gen utilise Flex, la différence ici c'est que ce projet compile et link le parseur qui lui est écrit en C.
Voir l'[implementation Rust](https://github.com/doy/vt100-rust) et le [submodule](https://github.com/doy/libvt100/tree/b7d5ababc641e86e70308f182ad768b5fc1e99a1).

### Lalrpop
L'unités lexicales commentaires n'est pas encore prete, voir [354](https://github.com/lalrpop/lalrpop/issues/354) .

### Nom
Appuyé par ce papier :
http://spw17.langsec.org/papers/chifflier-parsing-in-2017.pdf -- Writing parsers like it is 2017 -- Démonstration de Nom/Rust.

## Autre
- http://smallcultfollowing.com/babysteps/blog/2015/09/14/lalrpop/
- https://github.com/rodrigorc/lemon_rust