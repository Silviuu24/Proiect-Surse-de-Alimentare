# Proiect-Surse-de-Alimentare
Proiect universitar (Anul IV) - Surse de Alimentare: Proiectarea, dimensionarea și simularea iterativă a unui etaj de alimentare.

## Structura Proiectului / Etape

* **`/Tema_01_Analiza_si_Dimensionare`**
  * Dimensionarea curenților și calculul eficienței pentru stabilizatoare liniare și convertoare Buck (12V, 5V, 3.3V).
* **`/Tema_02_Redresor_Filtru_Transformator`**
  * Redresor dublă alternanță în punte cu filtru capacitiv, pentru 12.5 V și 592.8 mA, cu riplu de aproximativ 0.6 V vârf la vârf.
  * Diode 1N5059, doi condensatori de 4700 µF în paralel, transformator BREVE TEZ16/D/10.5V.
* **`/Tema_03_Stabilizator_Liniar`**
  * Stabilizator liniar cu componente discrete, alimentat la 12.5 V cu riplu de 0.63 V, care furnizează 12 V la 100 mA.
* **`/Tema_04_Stabilizator_Liniar_IC`**
  * Stabilizator liniar cu circuite integrate (LM7805 și LM317), alimentat la 12.5 V cu riplu de 0.63 V, care furnizează 5 V la 200 mA.
* **`/Tema_05_Convertor_Buck`**
  * Convertor CC-CC coborâtor (buck) la 100 kHz, alimentat la 12.5 V cu riplu de 0.63 V, care furnizează 3.3 V la 1 A pe o sarcină de curent constant.
  * PMOS NDT2955 (simulat cu FDS4953), diodă Schottky RBR2MM60A, bobină de 47 µH și doi condensatori de 47 µF în paralel. În simulare ondulația la ieșire este de aproximativ 17 mV vârf la vârf, iar randamentul estimat este de aproximativ 87.5%.
