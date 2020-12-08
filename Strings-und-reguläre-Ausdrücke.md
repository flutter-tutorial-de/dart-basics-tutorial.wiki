= Einleitung =
Viele Programme gehen mit Texten um. Dazu kann der Datentyp '''String''' genutzt werden.

Wenn es um Suche in Texten geht, bietet die Informatik ein sehr mächtiges Werkzeug an, die regulären Ausdrücke. Wie man in Dart damit hantiert, wird unten gezeigt.

= String-Konstanten =

Texte bestehen aus sichtbaren Zeichen (Buchstaben, Ziffern, ...) und aus Steuerzeichen: Zeilenwechsel, Tabulator ...
Wegen dieser Steuerzeichen verkompliziert sich die Darstellung von String-Konstanten.

* Per Konvention werden Stringkonstanten mit einfachen Apostrophen eingeschlossen: 'Hallo', man sagt auch der Apostroph wird als Delimiter benutzt.
* Kommt im Text aber mindestens ein Apostroph vor, kann als Delimiter das "Gänsefüßchen" benutzt werden: "Sie nannten ihn 'Django'"
* Kommen sowohl Apostroph und Gänsefüßchen im Text vor, muss man auf das "Fluchtsymbol" \ (Gegenstrich, englisch Backslash) zurückgreifen: "' und \" sind Delimiter".
* Dieser Trick wird auch für Steuerzeichen angewendet:
** \n bedeutet Zeilenwechsel (englisch line feed)
** \r bedeutet Wagenrücklauf: Kranke Windowsprogramme schreiben heute immer noch für Zeilenwechsel die Kombination \r\n statt \n
** \t bedeutet Tabulator
** \$ bedeutet $: Das ist wegen der Interpolation (siehe unten) notwendig.
** \x1b bedeutet das ASCII-Zeichen mit dem Hexadezimalcode 1B, das ist das ESC-Zeichen
** \\ bedeutet den Gegenstrich selber
Kommen viele Gegenstriche im Text vor, so muss jedes doppelt notiert werden, was den Programmtext schwerer lesbar macht. Daher gibt es einen Weg, die Sonderbedeutung des Gegenstrichs auszuschalten: Man fügt vor dem Delimter ein 'r' ein ('r' steht für 'raw', roh). <code>final path = r'c:\a\b\c\d\e';</code>
* mit 'r' markierte Stringkonstanten werden auch nicht interpoliert (siehe weiter unten).

Zeilenwechsel können, wie oben beschrieben mittels '\n' in Texten notiert werden. Das wird aber unlesbar, wenn ein Text viele Zeilen umfasst: Die Stringkonstanten mit Delimiter ' und " müssen nämlich in einer Zeile definiert sein, sonst ist das ein Syntaxfehler.
Die Lösung sind zwei weitere Delimiter <code>'''</code> und <code>"""</code>, die Zeilenwechsel innerhalb der Delimiter zulassen:
<pre>final text1 = '''Adam
Berta
Eva
''';
final csvData = """1;'Adam Aster'
2;'Berta Besen'
3;'Eva Eden'
""";
</pre>

== Interpolation ==

Interpolation von Stringkonstanten bedeutet, dass diese auf Platzhalter untersucht werden, die dann durch die Werte der Platzhalter ersetzt werden.
* Platzhalter beginnen mit dem Dollarzeichen '$'.
* Folgt dem $ ein Name, wird das als Variablennamen interpretiert. <code>const name 'adam'; final anrede = 'Herr $name';</code>
* Folgt dem $ ein mit geweiften Klammer eingeschlossener Text, wird dieser Text als Programmcode interpretiert:
** final set = <int>{1, 2, 3}; print('Länge: ${set.length} Wert: ${3.77+4*99}');<code>
* Interpolation findet bei alle Stringkonstanten (also mit allen 4 Delimitern) statt, die nicht als "raw" markiert sind.

== Stringmanipulationen ==
Strings sind unveränderliche Objekte: sie können nicht verändert werden. Stringmanipulation bedeutet also nur, Eigenschaften eines Strings abzufragen oder  aus einem oder mehreren Strings einen neuen String zu erzeugen.

<pre>void main(){
  const table = '''1,adam,2020
2,berta,1998
3,charly,2010''';
  print('Zeichenzahl: ${table.length} Tabelle:\n$table');
  print(table.contains('berta') ? 'berta gefunden' : 'berta nicht gefunden');
  
</pre>
