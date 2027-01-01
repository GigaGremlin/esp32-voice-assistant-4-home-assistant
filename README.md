<div align="center">
  <img width="600" alt="VA-Moon" src="https://github.com/user-attachments/assets/c9c8cb89-40a4-4bee-bc80-fd2fa3c6d50e" />
</div>


---

## 📻 Über dieses Projekt

**(ESP32-S3 WROOM-1-N16-R8) Home Assistant Voice Assistant Pro Version**

Meinen Ersatz für den M5AtomEcho gibt es jetzt auch in der Pro Version als Voice Assistant für Home Assistant.

Die Pro Version meines “Voice Assistant“ unterscheidet sich von der Standardausführung durch ein zusätzlich integriertes Radarmodul, einen kleinen physikalischen Button auf der Rückseite und einen vorgeschalteten “CH224K USB-C Schnellladeregler“. Die nötige Pinbelegung für den Anschluss am “ESP32“ findet sich wie immer als Tabelle in meiner “YAML-Firmware-Datei“.

**Update: ab sofort funktioniert Music Assistant mit meiner letzten Firmware einwandfrei!!!**

Die Liste der Komponenten ist wie gewohnt sehr einfach und preiswert gehalten.

Ich verwende die üblichen Verdächtigen: einen Max98357A als Verstärker und ein INMP441 als Mikrofon. Die LED ist eine adressierbare WS2812 mit 5 Volt. Für die gestiegenen Anforderungen habe ich jetzt einen CH224K USB-C Schnellladeregler als Spannungsverteiler vorgeschaltet. Durch dessen Verwendung könnte man jetzt sogar mehrere LEDs anbinden (Einfach die LED-Anzahl in der YAML erhöhen) oder andere Sensor-Module einbinden.

Und was Preis und Leistung angeht, ist dieser Voice Assistant für Home Assistant, gemessen an vergleichbaren Assistenten, immer noch deutlich preiswerter und durch den integrierten Präsenzmelder ist er sogar überlegen, da Anbindung & Steuerung nicht über eine zusätzliche Bluetooth- oder ZigBee-Verbindung erfolgt.

* **🛠 Baukosten ohne den 3D Druck:** ca. 35€
* **💵 Geschätzter Marktwert:** 80-120 Euro

---

**(ESP32-S3 WROOM-1-N16-R8) Home Assistant Voice Assistant Pro Version**

My replacement for the M5AtomEcho is now also available in a Pro Version as a Voice Assistant for Home Assistant.

The Pro Version of my "Voice Assistant" differs from the standard model by including an additional radar module, a small physical button on the back, and a preceding "CH224K USB-C Fast Charge Controller". As always, the necessary pinout for connecting to the "ESP32" can be found as a table in my "YAML firmware file."

**Update: Music Assistant is now working perfectly with my latest firmware!!!**

The component list is, as usual, kept very simple and inexpensive. I am using the usual suspects: a Max98357A as an amplifier and an INMP441 as a microphone. The LED is an addressable WS2812 operating at 5 volts. To meet the increased demands, I have now installed a CH224K USB-C Fast Charge Controller as a preceding voltage distributor. By using it, you could now even connect multiple LEDs (simply increase the LED count in the YAML) or integrate other sensor modules.

Regarding price and performance, this Voice Assistant for Home Assistant is still significantly less expensive compared to similar assistants, and due to the integrated presence detector, it is even superior, as connection and control do not require an additional Bluetooth or ZigBee link.

* **🛠 Construction costs without 3D print:** approx. €35
* **💵 Estimated market value:** €80–120

---

> [!NOTE]
> **Anschlussbelegung:** Die notwendige Anschlussbelegung ist natürlich in die YAML-Datei integriert.<p> 
> **Pinout:** Of course, the necessary pinout is integrated into the YAML file as well.

---

<div align="center">
  <img width="800" alt="Pinbelegung" src="https://github.com/user-attachments/assets/3639ec3c-d429-47fd-81cf-6061cc5eb183" />
</div></div>

---
<div align="center">
<img width="1780" height="1001" alt="OldPinOut" src="https://github.com/user-attachments/assets/c61b4f29-c43c-4f6b-93c3-e1e6ee75760e" />
</div></div>

---

<div align="center">
  <img width="800" alt="InsideView" src="https://github.com/user-attachments/assets/c6c4eb46-9b17-49e7-bda7-7e0bb6c6b25a" />
</div></div>

---
* **Achtung !!!** - Da ich für meine letzten S3 Module die preiswerten Versionen von Ali gekauft habe und es mir nicht gelungen ist darauf die gleiche Standardkonfiguration zum laufen zu bringen, wie bei meinen Marken Modulen,
verstehe ich jetzt auch die Probleme, die einige von Euch beim Nachbau hatten.
* Um diese Probleme direkt zu beseitigen, habe ich nun doch die GPIO's für den MAX98357 und das INMP441 getrennt und eine eigene Firmware, basierend auf der neuen Verkabelung erstellt.
* Mit dieser Änderung funktionieren dann auch die Klon-Module als Voice Assistant und Music Assistant Satelliten. 
* Und das lästige Störgeräusch beim Booten ist damit ebenfalls Geschichte.
* **Das Video zur Neuerung ist noch in Arbeit**
---
<div align="center">
<img width="1758" height="989" alt="NewPinOut" src="https://github.com/user-attachments/assets/70ba4db3-5a9c-44b0-86f1-cea102ede2b1" />
</div></div>

---
* *******************************************************************************
### 📡 Aber was, wenn ich kein Radar-Modul will ⁉️
... kein Problem, dann diese Kabel einfach weglassen...
Meine neue Firmware-GUI Version kann jetzt beide Varianten aus der 
neuen Universal-Firmware für Deine Home Assistant Ansprüche erstellen. 

📎Wer kein LD2410 Radar Modul nutzt, kann einfach den Haken in der GUI weglassen. 
Die Standardeinstellung ist ausgeschaltet, aber alle anderen sollten den Haken setzen! 
Hier kann jetzt auch direkt an einigen anderen “Stellschrauben“ gedreht werden.
* *******************************************************************************
---


# 🔌 ACHTUNG - Neue LineOut-Variante (PCM5102A)
  <div align="center">
  <a href="https://gigagremlin.github.io/esp32-voice-assistant-4-home-assistant/PinLayout_PCM5102A_GGFW-VAxx_1.2.html">
    <img src="https://img.shields.io/badge/NEU%21-Neue%20Hardware--Version%20mit%20Line--Out-c3002f?style=for-the-badge&labelColor=ffb300" alt="NEU! Neue Hardware-Version mit Line-Out" height="40">
  </a>
  <p>📄 <a href="https://gigagremlin.github.io/esp32-voice-assistant-4-home-assistant/PinLayout_PCM5102A_GGFW-VAxx_1.2.html"><b>Pin-Layout &amp; Verdrahtungsplan — Komplette Anleitung</b></a></p>
  <p>🔊 <i>Ergänzung zur Pro-Version: Der Umstieg vom MAX98357A auf den PCM5102A (Line-Out)
    <p> Verdrahtungsplan, Lötpunkte &amp; was entfällt... </i></p>
</div></div>

---
---

# 🛠️ Downloads & Firmware

* *******************************************************************************

## 1.1 ‼️NEU - Online Tool zur Personalisierung der Firmware‼️
### **Achtung !!!** - Nutze am einfachsten das neue 🪄 Online-Tool, <p> um WLAN-Daten und Namen direkt in der Firmware anzupassen.
* 🌐 [**GGFW Generator Webseite (online, ohne Installation)**](https://gigagremlin.github.io/esp32-voice-assistant-4-home-assistant/GGFW_Generator_Web.html)
  <p> das neue Konfigurations-GUI direkt im Browser, inkl. WakeWord-Auswahl.
<p>🧨🧨🧨💣🧨🧨🧨💣🧨🧨🧨💣🧨🧨🧨💣🧨🧨🧨💣🧨🧨🧨💣🧨🧨🧨
  
## 1.2 🎙️ [**Eigene WakeWords als ZIP**](https://github.com/GigaGremlin/esp32-voice-assistant-4-home-assistant/tree/main/WakeWord) <p> 
[**Hey BigBrother, Hey Charlie, Hey McFly, Hey BrainBug**](https://github.com/GigaGremlin/esp32-voice-assistant-4-home-assistant/tree/main/WakeWord)
  <p> (je ZIP mit JSON + TFLITE - entpacken nach `/config/wakewords/`).
  <p>🧨🧨🧨💣🧨🧨🧨💣🧨🧨🧨💣🧨🧨🧨💣🧨🧨🧨💣🧨🧨🧨💣🧨🧨🧨
    
## 1.3 💾 Offline Tools zur Personalisierung der Firmware
**Wichtig !!!** - für die neue Universal Firmware gibt es natürlich auch ein neues GuiTool **ESPhome_GUI-V5.exe**
Die **ESPhome_GUI-V5.exe** erfüllt die gleichen Funktionen wie die neue Web-Version, 
<p> nur die automatische Download-Funktion für die Custom Wake Words sind nicht enthalten!

* 🎛 [**New GGFW-Personalizer Tool (ESPhome_GUI-V5.exe)**](gui-tool/)<p> 
**Nutze dieses offline Tool, um Deine WLAN-Daten und Namen in der Firmware anzupassen.**

* *******************************************************************************
* *******************************************************************************

**Wähle die passende Firmware Version für deine Hardware:**
* *******************************************************************************

### 2.1 Firmware ‼️new PinOut Version‼️ (YAML Dateien)
**(Achtung - Bitte nur noch die Neue Version verwenden !!!)**
* 📥 [**Universal Version 2.0**](firmware/new/GGFW-ESP32S3-VAxx_Universal_2.0.yaml) <p>
* ‼️Neue Hardware-Version‼️mit ☢️Line-Out oder Verstärker (also PCM5102A statt MAX98357A) <p>
  [🔌 Pin-Layout & Verdrahtungsplan](https://gigagremlin.github.io/esp32-voice-assistant-4-home-assistant/PinLayout_PCM5102A_GGFW-VAxx_1.2.html)
  
---
*  Aktuelles Universal-Setup ([**Release [v2.1.0]**](https://github.com/GigaGremlin/esp32-voice-assistant-4-home-assistant/releases/tag/v2.1.0)).
* 📥 [**New PinOut Version - Universal Version**](firmware/new/) – Optimiert für alle S3 Module.
* 📥 [**Universal 1.2 – PCM5102A Line-Out Variante**](firmware/new/GGFW-ESP32S3-VAxx_Universal_1.2_PCM5102A.yaml)

* 📁 [Alle Firmware-Versionen durchsuchen](firmware/)

---

### 2.2 Firmware ☣️old PinOut Version☣️ (YAML Dateien)
* 📥 [**Standard Version**](firmware/standard/) – Ohne Radar-Modul.
* 📥 [**Radar Version**](firmware/radar/) – Optimiert für Anwesenheitserkennung.

* *******************************************************************************
* *******************************************************************************

### 3. Gehäuse & 3D-Druck
* 📐 [3D-Druck Dateien (STL)](3D-Print/)
* 📢 [**MaxiRadar-Version (S3-MaxiBox mit Radar, 9 STL)**](3D-Print/MaxiRadar-Version/) – Gehäuse-Set für die MaxiRadar-Variante (BassTube, Bottom, Center, Feet, Top, Switch, …).

**Update: Dezember 2026** – Neues Großes Maxi-Gehäuse für einen 6,5" / 165mm Lautsprecher:
<div align="center">

<img width="600" alt="MAXI-Bild1" src="https://github.com/user-attachments/assets/b0ab8473-601c-4b35-af04-77e85fb12c57" />

<img width="600" alt="MAXI-Bild2" src="https://github.com/user-attachments/assets/be955554-6805-4c67-800c-224f3f28935a" />





* *******************************************************************************
**Es gibt jetzt auch eine neue universal 2,5"-Speaker-Halterung die mit M4 Schrauben funktioniert.**
 <div align="center">
 <img width="600" alt="580807115-7a6f5869-720b-4f5d-b7a7-12fa84b45a18" src="https://github.com/user-attachments/assets/40f5ff08-15df-44f6-8cd7-4ebcbf78a65e" />
 <img width="600" alt="580807122-5cfd4770-a97f-4e9b-b890-d0ceec711f99" src="https://github.com/user-attachments/assets/fd9dd83e-cfaa-40ca-b82b-213aaf0ef9d1" />

* *******************************************************************************
* *******************************************************************************

### 4. Home Assistant - Integration
* 🏠 [**Home Assistant Beispiel-Konfigurationen**](home-assistant-examples/)

**Hier findest du YAML-Ausschnitte für Dashboards und Automatisierungen.**

</div></div>

---

<div align="center">
<i>Zuletzt aktualisiert: 1 Januar 2027</i>
</div>

</div></div>   
<div align="center">
   <a href="https://gigagremlin.de">
    <img src="https://img.shields.io/badge/Made%20by-GigaGremlin-blue?style=for-the-badge" alt="GigaGremlin Website" />
  </a>
</div>
