= Links =
* [[Funktion]]
* [https://www.heise.de/autos/artikel/Bremsenergierueckgewinnung-und-ihr-Wirkungsgrad-4340576.html Hinweis auf Wirkungsgrad]

= Zielsetzung =
Es soll die Energie berechnet werden, die beim einer Bergabfahrt zurückgewonnen wird (den Akku lädt).

Physikalisch wird also die Differenz der Lageenergie und ein Wirkungsgrad benötigt:
* Energie = Höhendifferenz * Gewichtskraft * Wirkungsfaktor
* Gewichtskraft = Masse * Beschleunigung

= Programmcode =
<pre>/// Berechnet den Energiegewinn aus [masse] in kg und [hoehe] in m bei einem Wirkungsgrad von 60%.
/// Ergebnis in kWh
double bergab(double masse, double hoehe){
  return masse * 10 * hoehe * 0.6 * 2.77E-7;
}
</pre>
* <code>double hoehe</code> Der Parametername darf keine Umlaute enthalten.
* <code>masse * 10</code> Masse mal Beschleunigung (rund 10 m/s²)
* <code>* 0.6</code> der Wirkfaktor (60%)
* <code>* 2.77E-7</code> Umrechnungsfaktor Joule nach kWh
