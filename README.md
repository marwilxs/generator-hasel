# Generator haseł

Strona działająca w całości w przeglądarce: hasła losuje `crypto.getRandomValues`, nic nie jest wysyłane ani zapisywane poza ustawieniami (localStorage).

## Możliwości

- długość od 4 do 128 znaków; małe i duże litery, cyfry, znaki specjalne (zestaw do edycji)
- podział na 2–16 sekcji wybranym separatorem; separatory są doliczane do podanej liczby znaków
- trzy rodzaje: losowe, łatwe do odczytania (sylaby bez mylących się znaków), znane słowa
- języki słów: łacina, polski, angielski, niemiecki, hiszpański, włoski, francuski
- szacunek siły w bitach entropii, liczony z faktycznej wielkości puli (nie z wyglądu hasła)

## Uruchomienie

Otwórz `index.html`. Plik `slowa.js` musi leżeć w tym samym folderze.

## Źródła słów

- łacina: [WORDS](https://github.com/mk270/whitakers-words), William Whitaker, dowolne użycie
- pozostałe języki: listy częstości [wordfreq](https://github.com/rspeer/wordfreq) (Robyn Speer), CC BY-SA 4.0, przefiltrowane słownikami Hunspell i pozbawione znaków diakrytycznych; `slowa.js` jest w tej części udostępniany na tej samej licencji
