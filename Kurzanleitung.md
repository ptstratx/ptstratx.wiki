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
<br/><br/>Derzeit stehen folgende Strategien zur Verfügung:

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/BuyWiki.png" align="right" height="500" width="400">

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
* DEFAULT_buy_Value setzt den Wert des ausgewählten Indikators, auf welchem getriggert wird, z.B. EMAGAIN -0.5.

* DEFAULT_Buy_Value_Limit begrenzt den Bereich des Indikators, z.B.:

  EMAGAIN -0.5 / -1.5 ist nur „True“ wenn der Gain sich im Bereich von -0.5 -- -1.5 befindet. Darunter oder darüber ist der Indikator False.


**Bitte beachten:**
Mit ProfitTrailer sind nur bestimmte, von der jeweiligen Börse vorgegebene Perioden möglich.
Auch mit Tradingview sind nur bestimmte vorgegebene Perioden möglich.


**Hinweise:**
* MACD ist „true“ wenn MACD_fast die MACD_slow von unten kreuzt und bleib solange „true“ bis die MACD_fast die MACD_slow von oben kreuzt. MACD beachtet derzeit weder das buy_value oder das limit_value.
* StochRSI ist „true“ wenn k, d kreuzt und k sich vom Wert unter dem eingestellten Buyvalue befindet. Das limit_value  ist derzeit ohne Funktion.
* Beim MACD und StochRSI warten wir auf die endgültige PT2 Implementierung und werden das dann versuchen entsprechend der PT2 Funktionsweise nachzubauen.

***

**Indikatoren Parameter**

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/IndiWiki.png" align="right" height="500" width="400">

Die Indikatoren-Parameter sind essenziell für die Berechnung der Indikatoren für Buy, Sell und DCA

Wie die einzelnen Parameter einen Indikator ergeben, wird hier nicht weiter beschrieben. Bei Bedarf kann es im Internet recherchiert werden.

Ansonsten sind die Parameter mit ihren Beschreibungen selbsterklärend. 

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>


***

**DCA Strategie**

Bis zu 3 Indikatoren können für DCA kombiniert werden, wobei DCA Anderson in der aktuellen Version automatisch immer einer der 3 möglichen Indikatoren ist. 

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/DCAWiki.png" align="right" height="500" width="400">

* Will man die DCA Stufen bei unterschiedlichen Drops auslösen lassen, muss man bei den DCA_Buy_Trigger unterschiedliche Werte eintragen.  
* Wenn man immer auf demselben Drop auslösen möchte, muss man bei allen DCA Anderson-Stufen denselben Wert eingeben.
* Wenn man Anderson abschalten möchte, dann setzt man einfach DCA_Buy_Trigger1 auf einen sehr hohen Wert, z.B. -99.

Die beiden zusätzlichen Indikatoren werden genau wie die Buy-Indikatoren verwendet und hier nicht weiter beschrieben. Siehe oben.

**Hinweis:** DCA funktioniert aktuell nur, wenn ihr die Order Size auf 1 Contract eingestellt ist (ist die default einstellung), dies wird in einem künftigen Script Update behoben

<br/><br/><br/><br/><br/><br/><br/>

***

**Verkaufsstrategie**

2 Sell-Indikatoren sind derzeit mit unterschiedlichen Indikatoren kombinierbar:

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/SellWiki.png" align="right" height="300" width="350">

* GAIN
* HIGHBB
* RSI

Gain ist dabei immer automatisch die
DEFAULT_Sell_Strategy A

Felder:
* DEFAULT_Sell_Stratgey beschreibt den Indikator
* DEFAULT_Sell_Value den Wert, auf dem getriggert wird
* Period_Sell den Zeitbereich, aus dem der Sell-Indikator seine Daten bezieht

Stop_Loss_Value gibt den Drop an in % an, bei dem sofort verkauft wird.
Zudem triggert Stop_Loss von den anderen Verkaufsstragien unabhängig davon ob sie true oder false sind. Stop_loss kann deaktivert werden, wenn man den Stop_Loss_Value auf 0 setzt.

***
**Trailing**

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/TrailingWiki.png" align="right" height="150" width="350">

Felder:
* DEFAULT_Trailing_Buy, DEFAULT_Trailing_Dca_Buy und DEFAULT_Trailing_Profit geben den Trailing-Wert an, wie er auch im PT2 verwendet wird. 

Diese sind auch wie im PT2 preis-bezogene Trailing-Werte. 
Das Trailing startet erst wenn alle ausgewählten Indikatoren „True“ sind.

***

**Backtesting**

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/BacktestWiki.png" align="right" height="200" width="350">

Hier wird der Zeitbereich des Charts bestimmt, welcher von der Strategie zur Auswertung herangezogen wird.

<br/><br/><br/><br/><br/><br/>

***

**Grafische Darstellung**

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/PlottingWiki.png" align="right" height="400" width="350">

Das Plotten bezeichnet die Visualisierung der unterschiedlichen Indikatoren auf ihr Verhalten. Sie werden im Chart markiert, wenn sie „True“ sind.

* 1-5  	= 5 Buy-Indikatoren

* 6	= Gelbe Markierung im Chart, wenn alle verwendeten Buy-Indikatoren „True“ sind

* 7 = Orange Markierung im Chart, wenn alle verwendeten DCA-Indikatoren „True“ sind

* 8-10 	= 3 DCA-Indikatoren

* 11 	= Anzeige Buy-Indikatoren als Balken

* 12 	= Anzeige Buy-Indikatoren als Buchstaben (es werden in allen Bereichen die BUY-Indikatoren, welche „True“ sind, in den Chart geschrieben) So kann viel besser erkannt und eingestellt werden, wenn an einem guten Entry Point ein Indikator fehlt.

Die grünen Buchstaben stellen die Buy-Indikatoren und die orangenen Buchstaben die DCA-Buy-Indikatoren dar. 

***

Wir empfehlen zusätzlich unsere Chrome Extension "PTStratX - Share Settings", dieses erleichtert das Teilen von Settings ungemein.
https://chrome.google.com/webstore/detail/ptstratx-share-settings/kakgppgfnajffmjblicjelmojfafegof

Bekannte Probleme
Wenn Ihr irgendein seltsames Verhalten des Scriptes feststellt, liegt das häufig an Tradingview.
Lösungsansätze sind entweder die Seite neu zu laden, das Script neu hinzu zufügen oder den Browser komplett neu starten.
