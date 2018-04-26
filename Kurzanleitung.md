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


***
**Kaufstrategien**

5 Verschiedene Buy-Indikatoren können miteinander kombiniert werden, um eine perfekte Einkaufsstrategie zu finden. 


.                         |  .
|:--- |---:|
In ALL_Buy_Strategy lassen sich die verschiedensten Indikatoren auswählen.
Derzeit stehen <br/><br/> -EMAGAIN  <br/> -EMASPREAD  <br/>-SMAGAIN <br/>-SMASPREAD <br/>-SMACROSS <br/> -EMACROSS<br/>-HIGHBB<br/> -LOWBB<br/>-RSI<br/> -STOCHRSI<br/> -MACD<br/> <br/> zur Verfügung. <br/><br/> Wenn “--” als Strategie ausgewählt ist, <br/>wird die jeweilige Strategie nicht beachtet. | ![](https://github.com/ptstratx/ptstratx/blob/master/images/buyindis.jpg)
<br/><br/> Felder: <br/> -ALL_buy_Value setzt den Wert des ausgewählten Indikators, auf welchem getriggert wird, z.B. EMAGAIN -0.5. <br/> -ALL_Buy_Value_Limit begrenzt den Bereich des Indikators, z.B.: <br/> -EMAGAIN -0.5 / -1.5 ist nur „True“ wenn der Gain sich im Bereich von -0.5 -- -1.5 befindet. Darunter oder darüber ist der Indikator False. <br/> -Period_Buy gibt an, anhand welcher Periode der Indikator berechnet wird. EMAGAIN 1h, LOWBB 15min, RSI 1 Week etc. <br/> **Bitte beachten:** Mit ProfitTrailer sind nur bestimmte, von der jeweiligen Börse vorgegebene Perioden möglich. Auch mit Tradingview sind nur bestimmte vorgegebene Perioden möglich.





