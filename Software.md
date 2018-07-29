Alles über die Software...

# microSD Karte mit OS vorbereiten
* [Download Raspian Lite](https://www.raspberrypi.org/downloads/raspbian/)
* [Image auf microSD Karte schreiben](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)
* microSD Karte in Raspberry Pi einsetzen und booten

# Konfiguration
* Anmelden mit User "**pi**" und Passwort "**raspberry**" (Achtung US Keyboard Layout)

## Terminal
### Keyboard Layout konfigurieren
* `sudo nano /etc/default/keyboard`
* Folgende Einträge editieren:
<br />`XKBLAYOUT="de"`
<br />Press CTRL-X, then Y then ENTER to save the changes.

### Schriftgröße konfigurieren 
* `sudo nano /etc/default/console-setup`
* Folgende Einträge editieren:
<br />`FONTFACE="Terminus"`
<br />`FONTSIZE="16x32"`
<br />Press CTRL-X, then Y then ENTER to save the changes.

### Änderungen anwenden
* To apply these new settings to your command prompt without rebooting you can run the following command :
<br />`sudo /etc/init.d/console-setup restart`

## Hostname ändern

### Hostname Datei ändern
* `sudo nano /etc/hostname`
<br />_raspberrypi_ durch **wordcamptv-ds1** ersetzen
<br />Press CTRL-X, then Y then ENTER to save the changes.

### Hosts Datei ändern
* `sudo nano /etc/hosts`
<br />_raspberrypi_ durch **wordcamptv-ds1** ersetzen
<br />Press CTRL-X, then Y then ENTER to save the changes.

## Benutzer
### pi Passwort ändern
* `passwd`
<br />Changing password for pi.
<br />(current) UNIX password: **raspberry**
<br />Enter new UNIX password: **WordCampTV**
<br />Retype new UNIX password: **WordCampTV**
<br />passwd: password updated successfully

### pictures anlegen
* `sudo adduser pictures`
<br />...
<br />Enter new UNIX password: **WordCampTVpictures**
<br />Retype new UNIX password: **WordCampTVpictures**
<br />...
<br />Full Name []: **ENTER**
<br />Room Number []: **ENTER**
<br />Work Phone []: **ENTER**
<br />Home Phone []: **ENTER**
<br />Other []: **ENTER**
<br />Is the information correct? [Y/n] **ENTER**
* Da pictures später Zugriff auf den Videoausgang haben soll (/dev/fb0), muss er der Gruppe video hinzugefügt werden:
<br /> `sudo adduser pictures video`

## [WLAN konfigurieren](https://www.raspberrypi.org/documentation/configuration/wireless/)
* `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`
<br />Am Ende der Datei folgenden Zeilen einfügen:
<br />`network={`
<br />`    ssid="testing"`
<br />`    psk="testingPassword"`
<br />`}`
<br />Press CTRL-X, then Y then ENTER to save the changes.
* Änderungen auf Interface anwenden:
<br />`wpa_cli -i wlan0 reconfigure`
<br />`reboot`

## [System updaten](https://www.raspberrypi.org/documentation/raspbian/updating.md)
* `sudo apt-get -y update`
* `sudo apt-get -y dist-upgrade`

## Linux [framebuffer imageviewer](https://www.raspberrypi-spy.co.uk/2017/02/how-to-display-images-on-raspbian-command-line-with-fbi/) installieren
* `sudo apt-get -y update`
* `sudo apt-get -y install fbi`

