# Generator haseł

Strona działająca w całości w przeglądarce: hasła losuje `crypto.getRandomValues`, nic nie jest wysyłane ani zapisywane poza ustawieniami (localStorage).

## Możliwości

- trzy gotowe ustawienia: do wklejenia (losowe znaki), do przepisania (sylaby w 4 sekcjach), do zapamiętania (znane słowa w 4 sekcjach); długość dobierana jest jako najmniejsza, przy której średni czas złamania NTLM przekracza 100 lat (stała `MIN_LAT`)
- długość od 4 do 128 znaków; małe i duże litery, cyfry, znaki specjalne (zestaw do edycji)
- podział na 2–16 sekcji wybranym separatorem; separatory są doliczane do podanej liczby znaków
- trzy rodzaje: losowe, łatwe do odczytania (sylaby bez mylących się znaków), znane słowa
- języki słów: łacina, polski, angielski, niemiecki, hiszpański, włoski, francuski
- szacunek siły w bitach entropii, liczony z faktycznej wielkości puli (nie z wyglądu hasła)

## Czas złamania

Średni czas (połowa możliwości) ataku offline na 16 kartach RTX 5090: NTLM 340,1 GH/s na kartę ([pomiar Specops](https://specopssoft.com/blog/gpu-password-cracking-nvidia-amd/)), bcrypt cost 10 ok. 9,9 kH/s na kartę ([forum hashcat](https://hashcat.net/forum/printthread.php?tid=12524)). Prędkości są w stałej `PRED` w `index.html`.

## Uruchomienie

Otwórz `index.html`. Pliki `slowa.js` i `qr.js` muszą leżeć w tym samym folderze.

## Źródła słów

- łacina: [WORDS](https://github.com/mk270/whitakers-words), William Whitaker, dowolne użycie
- pozostałe języki: listy częstości [wordfreq](https://github.com/rspeer/wordfreq) (Robyn Speer), CC BY-SA 4.0, przefiltrowane słownikami Hunspell i pozbawione znaków diakrytycznych; `slowa.js` jest w tej części udostępniany na tej samej licencji

## Czcionka

Hasło wyświetla wbudowany [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) (SIL OFL 1.1, `CZCIONKA-LICENCJA.txt`), w którym I, l, 1 oraz O, 0 wyraźnie się różnią.

## Kod QR

Kod tworzy w przeglądarce biblioteka [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (Kazuhiko Arase, licencja MIT), plik `qr.js`.
