1. W. Goddard, *Speech Recognition Algorithm*, &bdquo;IT Chronicles&rdquo;, 4.04.2022
* [https://itchronicles.com/artificial-intelligence/speech-recognition-algorithms/](https://itchronicles.com/artificial-intelligence/speech-recognition-algorithms/)
* konwersja mowy z reprezentacji analogowej do cyfrowej (mikrofony)
* wizualizacja dźwięku za pomocą spektrogramów (częstotliwość, intensywność, czas)
* wyodrębnienie fonemów (najmniejszych cząstek znaczących w języku, odróżniających od siebie słowa)
* Hidden Markov Model
  * układanie fonemów we właściwej kolejności na podstawie prawdopodobieństwa
  * warstwa pierwsza (akustyczna) - przewidywanie prawdopodobieństwa fonemu w zależności od cech akustycznych (akcent, intonacja)
  * warstwa druga - prawdopodobieństwo wystąpienia fonemów po sobie w danym języku
  * warstwa trzecia - badanie prawdopodobieństwa wystąpienia po sobie określonych słów (relacje syntagmatyczne)
  * model dopasowany do sekwencyjnego charakteru mowy, ale mało elastyczny
* Sztuczne sieci neuronowe
  * elastyczność, zmienność w czasie
  * konieczność dużej ilości danych treningowych, brak dopasowania do sekwencyjnego charakteru mowy
  * wykrywanie subtelnych różnic w zależności od akcentu, wieku, płci itp.
  