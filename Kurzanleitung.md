**PTStratX – Multi time indicators**

_Kurzanleitung_

Erstmalig bis zu 5 Indikatoren in unterschiedlichen Zeitperioden (1 Min – 1 Woche) in einer Strategie testen und visualisieren! 
	
Mit dem Profit Trailer 2.0 sind Multi-Indikatoren-Settings für Buy, DCA und Sell möglich.	 	
Selbst erfahrene Trader und Chartanalysten haben nun große Schwierigkeiten eine passende Strategie zu erstellen.
 	 	
Mit unserem Script ist es ein leichtes, diese „beste“ Strategie zu finden, diese visuell zu prüfen und als Strategie mit historischen Daten backtesten zu können.
	 	 	
Man erkennt sofort, wie gut eine Strategie ist und über den Strategie Tester in TradigView auch, wie ertragreich diese gewesen wäre.
Allgemeine Hinweise
Für bestmögliche Ergebnisse muss man die Candle Periode des Charts auf 1,3 oder 5 min benutzen da dies dem Trailing, Buy, DCA und Sell verhalten des Profit Trailer am genauesten folgt.

Wenn man bei Null anfängt, empfehlen wir, zuerst eine höhere Diagrammperiode zu wählen, z.B. 30 min oder 1h, die ersten Einstellungen zu testen und dann die Periode wie oben beschrieben auf 1, 3 oder 5 min zu reduzieren und die Einstellungen zu verfeinern. 


<br/>
In ALL_Buy_Strategy lassen sich die verschiedensten Indikatoren auswählen.
Derzeit stehen


***
**Kaufstrategien**

5 Verschiedene Buy-Indikatoren können miteinander kombiniert werden, um eine perfekte Einkaufsstrategie zu finden. 
<br/>Derzeit stehen folgende Strategien zur Verfügung:
<p>

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/buyindis.jpg" align="right" height="600" width="480">

* EMAGAIN
* EMASPREAD
* SMAGAIN
* SMASPREAD
* SMACROSS
* EMACROSS
* HIGHBB
* LOWBB
* RSI
* STOCHRSI
* MACD


Wenn “--” als Strategie ausgewählt ist, wird die jeweilige Strategie nicht beachtet.

Felder:
* ALL_buy_Value setzt den Wert des ausgewählten Indikators, auf welchem getriggert wird, z.B. EMAGAIN -0.5.

* ALL_Buy_Value_Limit begrenzt den Bereich des Indikators, z.B.:

  EMAGAIN -0.5 / -1.5 ist nur „True“ wenn der Gain sich im Bereich von -0.5 -- -1.5 befindet. Darunter oder darüber ist der Indikator False.

* Period_Buy gibt an, anhand welcher Periode der 
Indikator berechnet wird. EMAGAIN 1h, LOWBB 15min, RSI 1 Week etc.

**Bitte beachten:**
Mit ProfitTrailer sind nur bestimmte, von der jeweiligen Börse vorgegebene Perioden möglich.
Auch mit Tradingview sind nur bestimmte vorgegebene Perioden möglich.


**Hinweise:**
* MACD ist „true“ wenn MACD_fast die MACD_slow von unten kreuzt und bleib solange „true“ bis die MACD_fast die MACD_slow von oben kreuzt. MACD beachtet derzeit weder das buy_value oder das limit_value.
* StochRSI ist „true“ wenn k, d kreuzt und k sich vom Wert unter dem eingestellten Buyvalue befindet. Das limit_value  ist derzeit ohne Funktion.
* Beim MACD und StochRSI warten wir auf die endgültige PT2 Implementierung und werden das dann versuchen entsprechend der PT2 Funktionsweise nachzubauen.


<p>