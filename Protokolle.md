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


***
## UDP

UDP ist ein verbindungsloses Protokoll und nicht zuverlässig. Diese beiden Begriffe bedeuten, dass keine explizite Verbindung zwischen den Kommunikationspartnern aufgebaut wird, sondern die Datenpakete einfach losgeschickt werden, und dass UDP weder garantiert, dass gesendete Pakete in der Reihenfolge ankommen, in der sie gesendet werden, noch dass sie überhaupt ankommen. Aufgrund dieser Einschränkungen können mit UDP jedoch vergleichsweise schnelle Übertragungen stattfinden, da beispielsweise keine Pakete neu angefordert oder gepuffert werden müssen.

Damit eignet sich UDP insbesondere für Mulitmedia-Anwendungen wie VoIP, Audio- oder Videostreaming oder Dateiübertragungen. Auf UDP baut auch das Protkoll NSF *(Network File System)* auf.

***
Quellen
-------
- Python 3 - Das umfassende Handbuch, Johannes Ernesti, Peter Kaiser, Rheinwerk Verlag, Bonn 2017, 5. Auflage