# **Esittely**

Arduino LED-kontrollerin koodilla Arduinoa voidaan käyttää ledinauhan ohjaimena. Ohjelmoitavissa olevia toimintoja on mm.  1. kellonaika, jolloin ledit käynnistyvät ja sammuvat
2. etäisyys, jolloin ledinauha vaihtaa "hengittävästä" tasaisesti palavaan "modeen"
3. ledien kirkkaus

Arduino LED-kontrolleriin tarvitaan
* Arduino -mikrokontrolleri
* DS1302 -RTC kello, joka pitää aikatiedot tallessa, vaikka Arduinosta katkaistaisiin virta
* HC-SR04 -etäisyyssensori
* 5V ledinauha
* Johdot
* Arduinon kaapeli ohjelmointia varten
* Arduinon ohjelmisto

Suositeltavaa
* Verkkovirtalähde Arduinolle

Optiot
* LCD -näyttö, johon voi tulostaa vaikkapa aikatiedot (pvm, kello jne.)
* Useampi ledinauha
* Korkeamman jännitteen ledinauha (esim. RGB nauha, jonka väriä voidaan vaihtaa), joka vaatii erillisen mosfet -ohjauksen ja lisävirtalähteen
