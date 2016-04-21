# Projektisuunnitelma
##Luokittelu
Julkinen

##Projektin kuvaus
Ryhmämme tekee huumorimielisen testisivun yli 18 vuotiaille erilaisille ihmisille. Testit eivät ole tehty totisesti ja ovat lähinnä tarkoitettu hauskaksi ja rennoksi ajanvietoksi. Sivustolle tulee profiili jokaiselle käyttäjälle. Profiilin ominaisuudet luetellaan myöhemmin. Sivulle on mahdollista ostaa mainospaikkoja, jotka liittyvät vastattuihin kyselyihin etäisellä tavalla. Muussa tapauksessa mainokset ovat sattuman varaisia.

Opintojaksolla pitää tehdä verkkosivu. Valitsimme kyselysivun sen mielenkiintoisuuden ja mahdollisuuksien vuoksi. Opintojaksoissa yhdistyy ohjelmistosuunnittelu, HTML ja PHP.

##Luvat
![Osapuolet](https://github.com/H9574/Ohjelmistosuunnittelu/blob/master/OsapuoletOhjelmistosuunnittelu.PNG)
Nämä documentaatiot omistaa JAMK, Sanna Räisänen ja Ellinoora Aurasmaa

###Asiakas
Asiakas on meidän tapauksessa kuvitteellinen.
Tiina Dolphin Virus 040383048022

###Ohjaajat
Juha Peltomäki ja Ari Rantala

##Työnjako
###Sanna
Sannan päärooli on PHP vastaava. Hän toteuttaa PHP:n vaikeimmat kohdat ja opettaa samalla Elliä.

###Elli
Ellin päärooli on HTML vastaava. Ellin työhön kuuluu mm. sivuston ulkonäkö, css ja kysymysten laatiminen ja niiden teko PHP:llä.

##Vastuut
|Kuka|Mitä|
|---|---|
|Sanna hoitaa:|PHP-koodin pääosin|
|  | Profiilit eli tietokannan |
|  | Evästemainokset |
|Elli hoitaa:|ssh ja html muotoilut|
|  | Sisällön luonti |
|  | Rakennesuunnittelun |
|  | Sihteerintyöt |

##Riskit
1=todennäköinen
3=mahdollista, mutta ei niin todennäköistä
5=tuskin tapahtuu

V1=hyvin vakavaa
V3=haastava tilanne
V5=harmillista
V7=ei merkitystä

|Todennäköisyys|Riski| Vakavuus | Miten hoidetaan | Kuka hoitaa |
|---|---|---|---|---|
| 5 | Joku kuolee ryhmästä | V1 | Viedään kukkia haudalle ja heittää lapaset nurkkaan | Eloon jäänyt |
| 5 | Sanna häviää | V1 | Sanna metsästetään keihäin ja kirvein | Elli |
| 3 | Elli häviää | V3 | Elli metsästetään haulikolla ja kissalla | Sanna |
| 2 | tiedostot/koodit katoaa tai rikkoutuu | V2 | Palautetaan tai tehdään uudelleen/korjataan. Ennalta ehkäistään tallentamalla monta versiota. | Elli, Sanna (Rantala Ari) |
| 5 | Luonnon katastrofi | V3 | Jäädään eloon | Kaikki |
| 3 | Piristeet loppuu | V2 | Se kumpi oli myöhässä/unohti hakee | Riippuu tilanteesta |
| 4 | Sanna sairastuu | V1 | Sanna parantelee itseään ja Elli koettaa selvitä | Sanna |
| 2 | Elli sairastuu | V3 | Elli koettaa parantua ja Sanna jatkaa entiseen malliin | Elli |
| 4 | Kotikone hajoaa | V3 | Siirtyy koulun koneelle | Koneen omistaja |
| 3 | Aika loppuu kesken | V3 | Anellaan armoa | Sanna ja Elli |
| 5 | Vaatimukset muuttuvat kesken projektin | V1 | Muutokset toteutetaan siltä osin imtä pystytään tai vaihtoehtoisesti neuvotellaan | Molemmat |



#Huomioitavat riskit ohjelmassa

|Todennäköisyys|Riski| Miten hoidetaan | Kuka hoitaa |
|---|---|---|---|
| 1 | Joku paskoo tietokannan ulkoa käsin | Laitetaan ehdot, millaista tietoa riveille saa ainoastaan syöttää | Sanna |

#Aikataulut
##Sanna
|Päivä|Tunnit|Mitä teki|
|---|---|---|
|xxx|1h|aiheen valinta ja ensimmäinen mockup-versio katsaus|
|xxx|2h|Dokumentaation aloitusta, keksitty asiakas ja user storeja|
|xxx|4h|sivujen perusteiden ohjelmointia kuten navbar ja yksinkertainen sisään kirjautuminen|
|xxx|2h|php perusteita, Ellille pikakurssi miten tehdä php:llä testejä|
|28.4.16|1h|Esitutkimusta|
|5.4.16|3h|Sekvenssikaavio ja User case|
|14.4.16|3h|tietokannan ohjelmoiminen mysql:n ja yritys yhdistää sivuihin (ei toimiva todellakaan)|
|17.4.16|5h|er-mallin tekeminen, tasomalli, dokumentteja|
|18.4.16|7h|tietokanna korjaus, sisään kirjautuminen tietokannassa olevilla tiedoilla, Ellin koodin tarkistusta|
|19.4.16|5h|tilin luominen, sessiomainosten luominen, yritys luoda profiilissa olevasta tiedosta mainos|
|20.4.16|6h|dokumentaatiota, profiilista mainoksen saamista toimimaan|
||yht: 39h||
##Elli
|Päivä|Tunnit|Mitä teki|
|---|---|---|
|xxx|2h|aiheen valinta ja ensimmäinen mockup-versio|
|xxx|2h|Kysely aiheiden keksiminen, keksitty asiakas, user story|
|xxx|5h|html ja css tekeminen|
|xxx|2h|Eläinkysely|
|28.4.16|3h|Sannan avustaminen (oksennussangon pitely)|
|4.4.16|3h|kaavioita|
|9.4.16|1h|psykopaattikysely, henkinenikäkysely|
|12.4.16|1h|koskakuoletkysely, älykkyyskysely|
|19.4.16|1,5h|reqular expression -lauseen tekeminen ja tarkistus|
|20.4.16|2h|dokumenttejen siistimistä|
||yht: 25h||