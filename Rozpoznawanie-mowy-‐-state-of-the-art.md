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
  
 2. J. Levis, R. Suvorov, *Automatic Speech Recognition*, *The Encyclopedia of Applied Linguistics*, Blackwell Publishing Ltd, 2013, [https://www.researchgate.net/profile/John-Levis/publication/261287458_Automatic_Speech_Recognition/links/5b52ae170f7e9b240ff51d22/Automatic-Speech-Recognition.pdf](https://www.researchgate.net/profile/John-Levis/publication/261287458_Automatic_Speech_Recognition/links/5b52ae170f7e9b240ff51d22/Automatic-Speech-Recognition.pdf)  

    2.1. Trzy główne kategorie systemów rozpoznawania mowy:
      * zależność od mówcy 
        * systemy zależne od mówcy - system musi być trenowany dla każdego indywidualnego mówcy
        * systemy niezależne od mówcy - dane treningowe zawierają próbki od różnych mówców
        * systemy adaptacyjne - system początkowo jest niezależny od mówcy, a następnie stopniowo dostosowuje się do konkretnego użytkownika poprzez trening
     * ciągłość mowy
       * systemy rozpoznawania izolowanych słów
       * systemy rozpoznawania połączonych słów - identyfikują słowa wypowiadane bez przerw pomiędzy nimi
       * systemy rozpoznawania mowy ciągłej
       * systemy wykrywania słów - wyodrębniają pojedyncze słowa i frazy z ciągłego strumienia mowy
     * rozmiar słownika (mały/duży)

     2.2. Trzy rodzaje błędów w rozpoznawaniu mowy:
       * błędy w dyskretnym rozpoznawaniu mowy 
         * błędy usuwania - system ignoruje wypowiedź ze względu na niewystarczającą głośność 
         * błędy wstawiania - system postrzega hałas jako jednostki mowy
         * błędy substytucji - system niepoprawnie identyfikuje wypowiedź
         * błędy odrzucenia - system odrzuca słowo, np. z powodu braku w słowniku
       * błędny w ciągłym rozpoznawaniu mowy 
         * błędy podziału - system identyfikuje pojedynczą jednostkę mowy jako dwie lub więcej
         * błędy fuzji - kilka jednostek mowy jest rozpoznawanych jako jedna
       * błędy w wykrywaniu słów
         * fałszywe odrzucenia
         * fałszywe alarmy


