## MEI/AV Wiki

### Elements needed for the encoding of audiovisual material

#### Header

title: `mei:title`
***

shelf mark(s): `identifier type="shelfmark"`
***

ownership: `mei:physLoc`
***

physical object (technical data): `mei:physDesc`
* Number of carrier materials: `mei:manifestation` (for each material a manifestation)
* Carrier type: `mei:carrierForm`
* Production level: Would that be relevant for the audio layer?  Is there also a corresponding vocabulary for audio?
* Runtime image: `mei:perfDuration type="video"`
* Runtime audio: `mei:perfDuration type="audio"`
* Abspielgeschwindigkeit B/s: `mei:playingSpeed` (mit Hilfe eines @unit-Attributs spezifizieren?, bislang geht nur @type)
* Abspielgeschwindigkeit cm/s: s.o.
* Abspielgeschwindigkeit U/min: s.o.
* Videostandardsystem: signalFormat o.Ä. scheint es noch nicht zu geben
* Bildseitenverhältnis (Original): frameType scheint es noch nicht zu geben
* Schwarzweiss/Farbe
* Ton/stumm
* Tonformat mono/stereo
* Textvermerke auf dem Filmträger außerhalb des Scanbereichs (z.B. Filmmaterialchargennummer)
* Materialfilm, bemalter Film, etc. - Informationen
* Begleitdokumente
* Bilddatei (Scannerausgabe, Dateiformat)
* Tondatei (Scannerausgabe, Dateiformat)
* Bild - Kodierungssoftware
* Bild - Codec
* Bild - Container
* Ton - Kodierungssoftware
* Ton - Codec
* Ton - Container
* Auflösung Breite in px
* Auflösung Höhe in px
* Farbtiefe in bit
* Farbraum
* Bittiefe Audio in bit
* Samplingrate in kHz
* Information zur Audiospurbelegung
* TC Informationen
* Kapitelmarken (STCs)
* Bitrate Mbit/Sek
* Besonderheiten Datei
* Zeitstempel der Datei
Digitalisierungsprozess
* Materialreinigung