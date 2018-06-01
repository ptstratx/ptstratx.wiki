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
* BBWIDTH
* RSI
* STOCH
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
* Beim StochRSI warten wir auf die endgültige PT2 Implementierung und werden das dann versuchen entsprechend der PT2 Funktionsweise nachzubauen.

***

**Indikatoren Parameter**

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/IndiWiki_1.png" align="right" height="444" width="400">

Die Indikatoren-Parameter sind essenziell für die Berechnung der Indikatoren für Buy, Sell und DCA

Wie die einzelnen Parameter einen Indikator ergeben, wird hier nicht weiter beschrieben. Bei Bedarf kann es im Internet recherchiert werden.

Ansonsten sind die Parameter mit ihren Beschreibungen selbsterklärend. 

**Bitte beachten:**
Die Perioden der Indikatoren sollten immer größer sein als die Chart Periode.

<br/><br/><br/><br/><br/>


***

**DCA Strategie**

Bis zu 3 Indikatoren können für DCA kombiniert werden, DCA Anderson ist darüber hinaus immer aktiv, sobald eine DCA Buystrat ausgewählt wurde.

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/DCAWiki_new.png" align="right" height="500" width="400">
<img src="https://github.com/ptstratx/ptstratx/blob/master/images/DCA_AndersonWiki.png" align="right" height="500" width="400">


* Will man die DCA Stufen bei unterschiedlichen Drops auslösen lassen, muss man bei den DCA_Buy_Trigger unterschiedliche Werte eintragen.  
* Wenn man immer auf demselben Drop auslösen möchte, muss man bei allen DCA Anderson-Stufen denselben Wert eingeben.
* Wenn man Anderson abschalten möchte, dann setzt man einfach die DCA_Buy_Trigger auf 0.

Die beiden zusätzlichen Indikatoren werden genau wie die Buy-Indikatoren verwendet und hier nicht weiter beschrieben. Siehe oben.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

***

**Verkaufsstrategie**

2 Sell-Indikatoren sind derzeit mit unterschiedlichen Indikatoren kombinierbar:

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/SellWiki_1.png" align="right" height="300" width="350">

* GAIN
* EMAGAIN
* EMASPREAD
* SMAGAIN
* SMASPREAD
* SMACROSS
* EMACROSS
* HIGHBB
* LOWBB
* RSI
* STOCH
* STOCHRSI
* MACD

Gain ist dabei immer automatisch die
DEFAULT_Sell_Strategy A

Felder:
* DEFAULT_Sell_Strategy beschreibt den Indikator
* DEFAULT_Sell_Value den Wert, auf dem getriggert wird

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

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/BacktestWiki_1.png" align="right" height="250" width="350">

Hier wird der Zeitbereich des Charts bestimmt, welcher von der Strategie zur Auswertung herangezogen wird.

<br/><br/><br/><br/><br/><br/>

***

**Grafische Darstellung**

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/PlottingWiki_1.png" align="right" height="450" width="350">

Das Plotten bezeichnet die Visualisierung der unterschiedlichen Indikatoren auf ihr Verhalten. Sie werden im Chart markiert, wenn sie „True“ sind.

* 2	= grübe Markierung im Chart, wenn alle verwendeten Buy-Indikatoren „True“ sind

* 3	= grüne Markierung im Chart mit Pfeilen, wenn alle verwendeten Buy-Indikatoren „True“ sind

* 4-8  	= 5 Buy-Indikatoren

* 9 = Orange Markierung im Chart, wenn alle verwendeten DCA-Indikatoren „True“ sind

* 10-12 = 3 DCA-Indikatoren

* 13 = rote Markierung im Chart, wenn alle verwendeten Sell-Indikatoren „True“ sind


Die grünen Buchstaben stellen die Buy-Indikatoren und die orangenen Buchstaben die DCA-Buy-Indikatoren dar. 

***

Wir empfehlen zusätzlich unsere Chrome Extension "PTStratX - Share Settings", dieses erleichtert das Teilen von Settings ungemein.

https://chrome.google.com/webstore/detail/ptstratx-share-settings/kakgppgfnajffmjblicjelmojfafegof

Bekannte Probleme
Wenn Ihr irgendein seltsames Verhalten des Scriptes feststellt, liegt das häufig an Tradingview.
Lösungsansätze sind entweder die Seite neu zu laden, das Script neu hinzu zufügen oder den Browser komplett neu starten.
Zudem ist es in letzter Zeit immer wieder vorgekommen, dass Tradingview kurz nach dem Hinzufügen des Indikators einen compilation error gemeldet hat, dies ist meist ein temporäres Problem von Tradingview.
Wenn der Fehler auftritt hilft es meistens es in Abstand von einigen Sekunden mehrmals zu versuchen das Script hinzuzufügen, bzw. auch mal 10-15 Minuten zu warten uns es dann nochmal zu probieren.
