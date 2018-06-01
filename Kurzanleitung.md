**PTStratX – Multi time indicators**

_Kurzanleitung_

Erstmalig bis zu 5 Indikatoren in unterschiedlichen Zeitperioden (1 Min – 1 Woche) in einer Strategie testen und visualisieren! 
	
Mit dem Profit Trailer 2.0 sind Multi-Indikatoren-Settings für Buy, DCA und Sell möglich.	 	
Selbst erfahrene Trader und Chartanalysten haben nun große Schwierigkeiten eine passende Strategie zu erstellen.
 	 	
Mit unserem Script ist es ein leichtes, diese „beste“ Strategie zu finden, diese visuell zu prüfen und als Strategie mit historischen Daten backtesten zu können.
	 	 	
Man erkennt sofort, wie gut eine Strategie ist und über den Strategie Tester in TradigView auch, wie ertragreich diese gewesen wäre.

**Allgemeine Hinweise:**

Für bestmögliche Ergebnisse, **die am ehesten mit PT vergleichbar sind**, muss man die Candle Periode des Charts auf 1,3 oder 5 min setzen da dies dem Trailing, Buy, DCA und Sell Verhalten des Profit Trailer am genauesten folgt.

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
* LOSS


Wenn “--” als Strategie ausgewählt ist, wird die jeweilige Strategie nicht beachtet.

Felder:
* DEFAULT_buy_Value setzt den Wert des ausgewählten Indikators, auf welchem getriggert wird, z.B. EMAGAIN -0.5.

* DEFAULT_Buy_Value_Limit begrenzt den Bereich des Indikators, z.B.:

  EMAGAIN -0.5 / -1.5 ist nur „True“ wenn der Gain sich im Bereich von -0.5 -- -1.5 befindet. Darunter oder darüber ist der Indikator False.

**Hinweise:**
* Beim StochRSI sind zum Teil größere Abweichungen aufgefallen, daher wird zurzeit davon abgeraten den StochRSI zu nutzen, wir stehen zurzeit mit dem PT zur Klärung im Kontakt 

***

**Indikatoren Parameter**

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/IndiWiki_1.png" align="right" height="444" width="400">

Die Indikatoren-Parameter sind essenziell für die Berechnung der Indikatoren für Buy, Sell und DCA

Wie die einzelnen Parameter einen Indikator ergeben, wird hier nicht weiter beschrieben. Bei Bedarf kann es im Internet / PT Wiki recherchiert werden.

[Indikator Settings](https://wiki.profittrailer.com/doku.php?id=indicators.properties)

Ansonsten sind die Parameter mit ihren Beschreibungen selbsterklärend. 

**Bitte beachten:**
Die Perioden der Indikatoren sollten immer größer sein als die Chart Periode.

Zudem sind mit ProfitTrailer nur bestimmte, von der jeweiligen Börse vorgegebene Perioden möglich.

***

**SOM Parameter**

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/SOMwiki.png" align="right" height="400" width="400">

Mit den **S**ell **O**nly **M**ode Parametern kannst du verschiedene Trigger setzen um zukünftige Buys zu verhindern und dadurch das Risiko von Käufen während schlechten Marktphasen reduzieren.

**Felder:**
* DEFAULT_rebuy_timeout und DEFAULT_DCA_rebuy_timeout setzen das Timeout in Minuten für weiter Nachkäufe, nachdem ein Coin das letzte mal gekauft (DCA) oder verkauft wurde.
* Weitere Erläuterungen zu dem rebuy_timeout und zu den weiteren Triggern kannst du dem Profit Trailer Wiki entnehmen [Sell Only Mode Settings](https://wiki.profittrailer.com/doku.php?id=pairs.properties#sell_only_mode_settings)

***

**DCA Strategie**

Bis zu 5 Strategien können für DCA kombiniert werden, DCA Anderson ist darüber hinaus immer aktiv, sobald eine DCA Buystrat ausgewählt wurde.

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/DCAWiki_new.png" align="right" height="500" width="400">
<img src="https://github.com/ptstratx/ptstratx/blob/master/images/DCA_AndersonWiki.png" align="right" height="500" width="400">

DEFAULT_DCA_max_buy_times definiert die maximale Anzahl an DCA Stufen.
Wenn es auf 0 eingestellt wird, ist die Funktion deaktiviert.

Mit einem Häckchen bei DEFAULT_DCA_ignore_sell_only_mode kann man DCA Käufe auch während SOM erlauben.

DEFAULT_DCA_buy_trigger (unnummeriert) ist immer aktiv wenn der jeweilige nummerierte DCA_buy_trigger auf 0 eingestellt sind, und automatisch ab der 10ten DCA Stufe (es sind bis zu 60 möglich mit PTSTratX)

Für DEFAULT_DCA_buy_percentage gilt analog zu DEFAULT_DCA_buy_trigger das gleiche.

Wenn man immer auf demselben Drop auslösen möchte, muss man bei allen DCA Anderson-Stufen denselben Wert eingeben, oder alternativ den DEFAULT_DCA_buy_Trigger (Parameter ohne Nummerierung verwenden) und alle Buy_Trigger mit Nummerierung auf 0 setzen

Wenn man DCA abschalten möchte, dann setzt man einfach den DEFAULT_DCA_buy_Trigger und DEFAULT_DCA_buy_Trigger_1 auf 0, oder alternativ wählt man für alle 5 DCA Strategien "--" aus.

<br/><br/><br/>

**Bitte beachten:**

Aufgrund der Tatsache, dass der Strategy Tester von Tradingview nur ganzzahlige Coins kauft, empfehlen wir das Verhältnis zwischen Initial Capital und Order Size so einstellt, dass ihr beim Initial Buy mindestens 1000 Contracts kauft, damit der Fehler bei der ersten DCA Stufe maximal 0.1% beträgt. <br/>
**Dies gilt nur wenn ihr DEFAULT_DCA_buy_percentage != 100 nutzt!!!**<br/>
Andererseits dürft allerdings auch nicht zu viele Contracts kaufen, da Tradingview Probleme mit großen Zahlen hat, ich glaube es waren 10^12 oder 10^15 Contracts (Vermutung Integer Overflow).<br/>
**Dies gilt auch für DEFAULT_DCA_buy_percentage = 100!!!**

***

**Verkaufsstrategie**

5 Sell-Indikatoren sind derzeit mit unterschiedlichen Indikatoren kombinierbar:

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/SellWiki_1.png" align="right" height="450" width="400">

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
Zudem triggert Stop_Loss unabhängig davon ob die anderen Verkaufsstragien true oder false sind. <br/>
Stop_loss kann deaktivert werden, wenn man den Stop_Loss_Value auf 0 setzt.

***
**Trailing**

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/TrailingWiki.png" align="right" height="150" width="350">

Felder:
* DEFAULT_Trailing_Buy, DEFAULT_Trailing_Dca_Buy und DEFAULT_Trailing_Profit geben den Trailing-Wert an, wie er auch im PT2 verwendet wird. 

Diese sind auch wie im PT2 preis-bezogene Trailing-Werte. 
Das Trailing startet erst wenn alle ausgewählten Indikatoren „True“ sind.

**Bitte beachten:**
Durch die Einschränkungen von Tradingview, hauptsächlich die maximale Auflösung von 1 Minuten Candles (PT erhält mehrere Preise Updates pro Minute) ist das Trailing nur eine Annäherung.<br/>
Wir haben es natürlich versucht möglichst genau zu implementieren, allerdings bleiben durch die Einschränkungen von  Tradingview nach wie vor Abweichungen, die mit steigender Chart Periode größer werden.
Nehmen wir uns z.B. einen 1h Chart her, dort bekommt man pro Stunde nur einen Preis geliefert, PT hat in dieser Stunde allerdings schon 60 * (Aktualisierungrate von PT / Minute ≈ 6) Preise erhalten.<br/>
Daher ist es eigentlich empfehlenswert Trailing nur im 1 Minuten Chart (maximal vielleicht noch im 3 oder 5 Minuten Chart) zu verwenden.

***

**Backtesting**

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/BacktestWiki_1.png" align="right" height="250" width="350">

Hier wird der Zeitbereich des Charts bestimmt, welcher von der Strategie zur Auswertung herangezogen wird.

<br/><br/><br/><br/><br/><br/>

***

**Grafische Darstellung**

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/PlottingWiki_1.png" align="right" height="450" width="350">

Wenn das Häckchen bei Show Setting Debug Mode with Letters gesetzt ist, werden die einzelnen Buy/DCA Strategien im Chart als Buchstaben dargestellt wenn sie true sind.
Allerdings muss dazu auch noch das Häckchen gesetzt sein bei z.B. Show Buystrat A für die Buy Strategie A.<br/>
Die grünen Buchstaben stellen die Buy-Indikatoren und die orangenen Buchstaben die DCA-Buy-Indikatoren dar. 

Show Buystrat ALL, Show DCA Buystrat ALL und Show SellStrat ALL werden alle nur über das jeweilige Häckchen dort ein-/ausgeschaltet und sind somit unabhängig von Show Setting Debug Mode with Letters.<br/>
Sie visualisieren den Zeitpunkt, wenn alle Buy-/DCA-/SellStrats true sind, durch die Darstellung von einem Balken. Dabei wird Buy als grüner, DCA als orangener und Sell als roter Balken dargestellt.<br/>
Die Visualisierung ignoriert einen aktiven SOM Modus.

Durch Show Trailing Debug Informations werden weitere Informationen zum Trailing dargestellt, wie z.B. der Trailing Startpreis.

Die SOM Trigger werden im Chart als Buchstaben dargestellt, wenn gerade SOM aktiv ist.
Dabei wird der min/max_change Trigger durch ein M, der dca_min/max_change Trigger durch ein MD, der Drop Trigger durch ein D und der Rise Trigger durch R visualisiert.<br/>
Die Buchstaben vom (DCA)max_change Trigger und vom Rise Trigger befinden sich über den Candles und vom (DCA)min_change Trigger und vom Drop Trigger unter den Candles

***

Wir empfehlen zusätzlich unsere Chrome Extension "PTStratX - Share Settings", dieses erleichtert das Teilen von Settings ungemein.

https://chrome.google.com/webstore/detail/ptstratx-share-settings/kakgppgfnajffmjblicjelmojfafegof

Bekannte Probleme
Wenn Ihr irgendein seltsames Verhalten des Scriptes feststellt, liegt das häufig an Tradingview.
Lösungsansätze sind entweder die Seite neu zu laden, das Script neu hinzu zufügen oder den Browser komplett neu starten.

Zudem ist es in letzter Zeit immer wieder vorgekommen, dass Tradingview kurz nach dem Hinzufügen des Indikators einen compilation error gemeldet hat, dies ist meist ein temporäres Problem von Tradingview.
Wenn der Fehler auftritt hilft es meistens es in Abstand von einigen Sekunden mehrmals zu versuchen das Script hinzuzufügen, bzw. auch mal 10-15 Minuten zu warten uns es dann nochmal zu probieren.
