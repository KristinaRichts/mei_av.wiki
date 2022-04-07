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
* Playback speed B/s: `mei:playingSpeed` (mit Hilfe eines @unit-Attributs spezifizieren?, bislang geht nur @type)
* Playback speed cm/s: s.o.
* Playback speed U/min: s.o. --> adjust values?
* Video standard system: there is no element like signalFormat or similar 
* Screen aspect ratio (original)/Bildseitenverhältnis (Original): there is no element like frameType or similar
* Black and white/color
* Sound/mute
* Sound/Audio format mono/stereo
* Text annotations on the film carrier outside the scan area (e.g. film material batch number) / Textvermerke auf dem Filmträger außerhalb des Scanbereichs (z.B. Filmmaterialchargennummer)
* Material film, painted film, etc.
* Accompanying documents; `mei:accMat`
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