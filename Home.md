Eigenschaften der Testdaten, für die Konsolidierung zweier Datensätze:

* In jedem Ausgangsdatensatz sollten Variablen sein, die in jeweils anderen Datensatz (nach Umbenennung) nicht vorkommen.

* Die generations.csv soll für jeden Ausgangsdatensatz überflüssige Zeilen enthalten, außerdem sollten Zeilen fehlen, d.h. Variablen nicht umbenannt werden.

* Die generations.csv enthält nicht eindeutige Umbenennungen:
    * für eine Ausgangsvariable gibt es zwei Zeilen
    * zwei unterschiedliche Ausgangsvariablen in einem Datensatz werden in die gleiche Ergebnisvariable umbennannt

* Folgende Fälle sollten auftauchen, wenn zwei Variablen nach der Umbenennung (durch generations.csv) gleich heißen:

    * Eine Variable ist in einem Datensatz eine Zeichenkette und im anderen Datensatz numerisch. 
    * Eine Variable hat in einem Datensatz ein Variablen-Label und im anderen Datensatz nicht. 
    * Eine Variable hat in einem Datensatz ein Labelset und im anderen Datensatz nicht. 
    * Ein Wert ist bei einer Variable in einem Datensatz gelabelt und im anderen Datensatz nicht. 
    * Ein Wert ist bei einer Variable in einem Datensatz mit einem anderen Text gelabelt als im anderen Datensatz.

* Die variables.csv enthält Zeilen für eine Variable, die nicht erzeugt wird.

* In der variables.csv fehlen Zeilen, für erzeugte Variablen.