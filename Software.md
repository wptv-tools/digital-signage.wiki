Alles über die Software...

# microSD Karte mit OS vorbereiten

* [Download Raspian Lite](https://www.raspberrypi.org/downloads/raspbian/)
* [Image auf microSD Karte schreiben](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)
* microSD Karte in Raspberry Pi einsetzen und booten
* Anmelden mit User "pi" und Passwort "raspberry" (Achtung US Keyboard Layout)
* Terminal Keyboard Layout konfigurieren
<br />`sudo nano /etc/default/keyboard`
* Folgende Einträge editieren:
<br />`XKBLAYOUT="de"`
<br />Press CTRL-X, then Y then ENTER to save the changes.
* Terminal Schriftgröße konfigurieren 
<br />`sudo nano /etc/default/console-setup`
* Folgende Einträge editieren:
<br />`FONTFACE="Terminus"`
<br />`FONTSIZE="16x32"`
<br />Press CTRL-X, then Y then ENTER to save the changes.
* To apply these new settings to your command prompt without rebooting you can run the following command :
<br />`sudo /etc/init.d/console-setup restart`
