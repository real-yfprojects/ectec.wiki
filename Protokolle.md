Ein Protokoll ist im Prinzip eine Sprache für die Kommunikation zwischen Computern oder Teilen von Computern.

Das rudimentärste Protokoll steht in der [Grafik](#Grafik_Protokolle) ganz unten. Dabei handelt es sich um eine blanke Leitung, über die Daten in Form elektrischer Impulse übermittelt werden. Darauf aufbauend existieren etwas abstraktere Protokolle wie Ethernet und IP. Doch der für Anwendungsprogrammierer eigentlich interessante Teil fängt erst oberhalb des IP-Protokolls an, nämlich bei den Transportprotokollen TCP und UDP.

Auf TCP und UDP bauen dann weitere Protokolle auf. _(z.B. HTTP auf TCP)_

***

<a id="Grafik_Protokolle">

![Netzwerkprotokollebenen (uebersichtlich)](http://ip-klaeden.selfhost.eu/netz/python/bilderklein/kleinosi.gif)

![Netzwerkprotokollebenen und Netzwerkprotokolle](https://i0.wp.com/bitfix.be/wp-content/uploads/2014/06/osi-model.gif)

***

## TCP

TCP ist ein verbindungsorientiertes und zuverlässiges Protokoll. Der Client baut eine Verbindung zum Server auf. Diese steht dann bis einer der beiden die Verbindung schließt. Auf Basis dieser Verbindung können dann Operationen durchgeführt werden. Dabei können sowohl Client und Server Daten *auch gleichzeitig* senden und empfangen. Fehlende oder unvollständige Pakete werden neu angefordert. Pakete werden außerdem gepuffert und dann in richtiger Reihenfolge weitergegeben. Die Funktionsweise, konkret in Python, zeigt die folgende Grafik:

![TCP Client-Server-Modell](http://openbook.rheinwerk-verlag.de/python/bilder/client-server.png)

## UDP

UDP ist ein verbindungsloses Protokoll und nicht zuverlässig. Diese beiden Begriffe bedeuten, dass keine explizite Verbindung zwischen den Kommunikationspartnern aufgebaut wird, sondern die Datenpakete einfach losgeschickt werden, und dass UDP weder garantiert, dass gesendete Pakete in der Reihenfolge ankommen, in der sie gesendet werden, noch dass sie überhaupt ankommen. Aufgrund dieser Einschränkungen können mit UDP jedoch vergleichsweise schnelle Übertragungen stattfinden, da beispielsweise keine Pakete neu angefordert oder gepuffert werden müssen.

Damit eignet sich UDP insbesondere für Mulitmedia-Anwendungen wie VoIP, Audio- oder Videostreaming oder Dateiübertragungen. Auf UDP baut auch das Protkoll NSF *(Network File System)* auf.

***
## HTTP 1

HTTP 1 ist ein textbasiertes und damit *human-readable* Protokoll. In HTTP 2 werden die Anfragen nicht mehr als Textzeichen gesendet, das Protokoll besteht hier nur noch aus verschiedenen Bytes, nicht mehr aus Wörtern. Wenn in einem Web Browser der Link zur URL `http://www.example.net/infotext.html` aktiviert wird, so wird an den Rechner mit dem Hostnamen `www.example.net` die Anfrage gerichtet, die Ressource `/infotext.html` zurückzusenden.

Der Name `www.example.net` wird dabei zuerst über das DNS-Protokoll in eine IP-Adresse umgesetzt. Zur Übertragung wird über TCP auf den Standard-Port 80 des HTTP-Servers eine HTTP-GET-Anforderung gesendet.

Anfrage:
```
GET /infotext.html HTTP/1.1
Host: www.example.net
```

Enthält der Link Zeichen, die in der Anfrage nicht erlaubt sind, werden diese %-kodiert. Zusätzliche Informationen wie Angaben über den Browser, zur gewünschten Sprache etc. können über den Header (Kopfzeilen) in jeder HTTP-Kommunikation übertragen werden. Mit dem „Host“-Feld lassen sich verschiedene DNS-Namen unter der gleichen IP-Adresse unterscheiden. Unter *HTTP/1.0* ist es optional, unter *HTTP/1.1* jedoch erforderlich. Sobald der Header mit einer Leerzeile (beziehungsweise zwei aufeinanderfolgenden Zeilenenden) abgeschlossen wird, sendet der Rechner, der einen Web-Server (an Port 80) betreibt, seinerseits eine HTTP-Antwort zurück. Diese besteht aus den Header-Informationen des Servers, einer Leerzeile und dem tatsächlichen Inhalt der Nachricht, also dem Dateiinhalt der `infotext.html`-Datei. Übertragen werden Dateien normalerweise in Seitenbeschreibungssprachen wie (X)HTML und alle ihre Ergänzungen, zum Beispiel Bilder, Stylesheets (CSS), Skripte (JavaScript) usw., die meistens von einem Browser in einer lesbaren Darstellung miteinander verbunden werden. Prinzipiell kann jede Datei in jedem beliebigen Format übertragen werden, wobei die „Datei“ auch dynamisch generiert werden kann und nicht auf dem Server als physische Datei vorhanden zu sein braucht (zum Beispiel bei Anwendung von CGI, SSI, JSP, PHP oder ASP.NET). Jede Zeile im Header wird durch den Zeilenumbruch `<CR><LF>` abgeschlossen. Die Leerzeile nach dem Header darf nur aus `<CR><LF>`, ohne eingeschlossenes Leerzeichen, bestehen.

Antwort:

```
HTTP/1.1 200 OK
Server: Apache/1.3.29 (Unix) PHP/4.3.4
Content-Length: 123456 (Größe von infotext.html in Byte)
Content-Language: de (nach RFC 3282 sowie RFC 1766)
Connection: close
Content-Type: text/html

(Inhalt von infotext.html)
```


Der Server sendet eine Fehlermeldung sowie einen Fehlercode zurück, wenn die Information aus irgendeinem Grund nicht gesendet werden kann, allerdings werden auch dann Statuscodes verwendet, wenn die Anfrage erfolgreich war, in dem Falle (meistens) 200 OK. Der genaue Ablauf dieses Vorgangs (Anfrage und Antwort) ist in der HTTP-Spezifikation festgelegt. 

Mehr auf [Wikipedia (Deutsch)](https://de.wikipedia.org/wiki/Hypertext_Transfer_Protocol)

***
Quellen
-------
- Python 3 - Das umfassende Handbuch, Johannes Ernesti, Peter Kaiser, Rheinwerk Verlag, Bonn 2017, 5. Auflage
- Wikipedia https://de.wikipedia.org/wiki/Hypertext_Transfer_Protocol abgerufen am 26.11.2020 um 20:00 Uhr