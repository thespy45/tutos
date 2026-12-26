# Introduction
Voici un tuto pour reprendre la main sur la passerelle Z-wave Philio Technology PSC03-1
# Specifications PSC03-1
![PSC03](https://skomplekt.com/files/uploads/product_1647137/main_img_p1573279_popup.jpg)
[PSC03 Gateway User ManualV1.1_20180613.pdf](https://products.z-wavealliance.org/wp-content/uploads/products/51664/PSC03%20Gateway%20User%20ManualV1.1_20180613.pdf)
Selon version :
 - Wireless 500 series Z-Wave module inside
 - Z-Wave S0/S2 Security
 - Higher output power ( +5dBm output power as compared to -2.5dBm 300
   series Z Wave module) to enhance more than 50% the communication
   range
 - Built in 110dB Siren
 - Wi-Fi + Ethernet port (WAN)
 - 2 internal and 1 external USB port for optional USB device expand
 - Built-in Z-Wave 5th GEN chip
 - Built-in MediaTek – MT7620 chip
 - DDR2   128MB, SPI Flash 16MB
 - Remote firmware upgrade
 - Invisible Antenna design, invisible wiring
 - Side LED for side background light
 - Front LED for icon background light
 - Optional rechargeable backup battery last for over 24hour when main power is off
## Boutons :
![Boutons au dos](https://github.com/thespy45/tutos/blob/980ebefcb2ba59f24331cf5d4fea8c2ab675c99c6f78d8de3395904075e0f4c7/images/z-wave-GW-01.png)
# Prérequis
 - [ ] Passerelle Hauppauge mySmartHome avec son alimentation USB/fiche ronde 1A 5V
 - [ ] 1 câble réseau RJ45
 - [ ] 1 câble Dupont - 3 fils
 - [ ] 1 Raspberry
 - [ ] 1 petit tournevis plat ou un levier de type iFixit
 ![iFixittool](https://cdn.shopify.com/s/files/1/0092/8133/9443/files/dPx63wucK43PlWnH.jpg?v=1728585528&width=100)

# Phase 1 : préparation

 1. Prendre la passerelle en main, la retourner puis faire coulisser le support vers le bas pour le retirer.
 2. Ouvrir le boitier à l'aide de l'outil de sorte que le circuit imprimé soit accessible
 3. Repérer les PIN **GND**, **TX** et **RX**
 4. Il faut utiliser un **cable Dupont** pour brancher des fils sur les 3 PIN
 5. Cette fois, c'est sur le Raspberry qu'il faut jouer, en utilisant le cablage suivant.
```mermaid
graph LR
A[Raspberry] --> AB((TX))
A --> AC((RX))
A --> AG((GND))
AB --> DB[RX]
AC --> DC[TX]
AG --> DG[GND]
DB --> D{z-wave gateway}
DC --> D
DG --> D
```
>**Astuce**:  pour trouver les bons PIN sur le Raspberry, RDV sur ce site : [RPi IO Pins – Raspberry Pi Projects](https://raspberry-projects.com/pi/pi-hardware/raspberry-pi-2-model-b/rpi2-model-b-io-pins)
Par exemple, sur un Raspberry Pi2, l'emplacement des broches est le suivant :
![Raspberry PINs](https://raspberry-projects.com/pi/wp-content/uploads/2015/03/rpi2_model_b_plus_io_pinouts.jpg)
                           
# Raspberry

# Phase 4 : création de l'image perso
Depuis le Rapsberry, taper les commandes suivantes, en remplaçant les valeurs par celles désirées (ligne 2 pour le mot de passe et dernière ligne pour l'IP):

    cat << 'EOF' > ~/philio-custom/zipato/run.sh
    echo -e "Z-wave27\nZ-wave27" | passwd root >/dev/null 2>&1
    stty -F /dev/ttyS0 115200 raw -echo 2>/dev/null
    echo -ne "\xA5\x03\x10\x02\xEE" > /dev/ttyS0
    echo -ne "\xA5\x03\x11\x02\xEF" > /dev/ttyS0
    killall socat 2>/dev/null
    /usr/bin/socat TCP-LISTEN:3333,fork,reuseaddr FILE:/dev/ttyACM0,b115200,raw,echo=0 &
    
    exit 0
    EOF
    chmod +x ~/philio-custom/zipato/run.sh
    genromfs -f ~/custom-zwave.bin -d ~/philio-custom
    scp -O -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa -oPubkeyAcceptedAlgorithms=+ssh-rsa ~/custom-zwave.bin root@192.168.2.126:/mnt/nand/dist/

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
