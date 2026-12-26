# Introduction
Voici un tuto pour reprendre la main sur la passerelle Z-wave Philio Technology PSC03-1
# Specifications PSC03-1
![PSC03](https://skomplekt.com/files/uploads/product_1647137/main_img_p1573279_popup.jpg)
[PSC03 Gateway User ManualV1.1_20180613.pdf](https://products.z-wavealliance.org/wp-content/uploads/products/51664/PSC03%20Gateway%20User%20ManualV1.1_20180613.pdf)
Selon version :
• Wireless 500 series Z-Wave module inside
• Z-Wave S0/S2 Security
• Higher output power ( +5dBm output power as compared to -2.5dBm 300 series Z Wave module) to enhance more than 50% the communication range • Built in 110dB Siren 
• Wi-Fi + Ethernet port (WAN)
• 2 internal and 1 external USB port for optional USB device expand
• Built-in Z-Wave 5th GEN chip
• Built-in MediaTek – MT7620 chip
• DDR2 128MB, SPI Flash 16MB
• Remote firmware upgrade
• Invisible Antenna design, Invisible wiring
• Side LED for side background light
• Front LED for icon background light
• Optional rechargeable backup battery last for over 24hour when main power is off
# Prérequis
 - Passerelle Hauppauge avec son alimentation USB/fiche ronde 1A 5V
- 1 câble réseau RJ45
 - 1 câble Dupont - 3 fils
 - 1 Raspberry

# Raspberry
```mermaid
graph LR
A[Raspberry] -- RX --> B((Dupont wire))
A --> C(Round Rect)
B -- TX --> D{z-wave gateway}
C --> D
```
# Markdown extensions

StackEdit extends the standard Markdown syntax by adding extra **Markdown extensions**, providing you with some nice features.

> **ProTip:** You can disable any **Markdown extension** in the **File properties** dialog.


## SmartyPants

SmartyPants converts ASCII punctuation characters into "smart" typographic punctuation HTML entities. For example:

|                |ASCII                          |HTML                         |
|----------------|-------------------------------|-----------------------------|
|Single backticks|`'Isn't this fun?'`            |'Isn't this fun?'            |
|Quotes          |`"Isn't this fun?"`            |"Isn't this fun?"            |
|Dashes          |`-- is en-dash, --- is em-dash`|-- is en-dash, --- is em-dash|




## UML diagrams

You can render UML diagrams using [Mermaid](https://mermaidjs.github.io/). For example, this will produce a sequence diagram:

```mermaid
sequenceDiagram
Alice ->> Bob: Hello Bob, how are you?
Bob-->>John: How about you John?
Bob--x Alice: I am good thanks!
Bob-x John: I am good thanks!
Note right of John: Bob thinks a long<br/>long time, so long<br/>that the text does<br/>not fit on a row.

Bob-->Alice: Checking with John...
Alice->John: Yes... John, how are you?
```

And this will produce a flow chart:

```mermaid
graph LR
A[Square Rect] -- Link text --> B((Circle))
A --> C(Round Rect)
B --> D{Rhombus}
C --> D
```
