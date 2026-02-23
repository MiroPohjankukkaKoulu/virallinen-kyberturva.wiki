a) tallenna asiat aina kolmeen fyysisesti mahdollisiman toisistaan riippumattomaan järjestelmään (vähintään)

b) tällä koneella minulla ei ole oikeuksia palomuuri asetuksiin. mutta tarkistan virtuaali koneella.

c) portteja on aina auki kun käytät windowsia ellet ole tehnyt koneestasi tiilis kiveä eli sulkenut jokaista porttia. portteja on 0-65535 välillä. hyvin tunnettuja portteja ovat 0-1023 nämä ovat systeemi palveluiden. rekisteröityjä portteja ovat 1024-49151, nämä ovat tiettyjen ohjelmien. muuttuvia portteja on 49152-6535, nämä ovat väliaikaisia portteja. hyökkääjät voivat käyttää  teoriassa kaikkia avoimia portteja mutta on portteja joiden avulla he voivat saavuttaa täyden järjestelmä kontrollin helpommin kuin toisilla. kuitenkin jos kaikki portit ovat kiinni se ei voi olla yhteydessä internettiin, ainakaan os järjestelmän tasolla eli ring nollassa.
portteja käytetään monien eri sovellusten samanaikaiseen viestintään verkon yli käyttämällä vain yhtä verkon ip osoitetta. eli ip osoitteella ohjataan data paketit oikeaan fyysiseen laitteeseen ja porttien avulla paketit jaetaanoikeille sovelluksille. eli kannttaa selvittää mitä portteja oikeasti tarvitsee ja sulkea muut, tämä vaikeuttaa käyttöä mutta lisää turvallisuutta. hyäkkääjien suosimia portteja esim. 22,23 ja 80/443.

d) tätä ei tarvinnut tehdä

e) sha256 arvon voi tarkistaa certutil kommandilla, eli mene ensin cmd ja siirry siellä cd komenolla tarkistettavan tiedostan kanssa samaan hakemistoon. leikitään että tiedoston nimi jonka haluat tarkistaa on "kakkaa.lumella.XD" ja se on hakemistossa C:\home\tarkeat sisällä. toimit näin:
1. cd C:\home\tarkeat
2. certutil -hashfile "kakkaa.lumella.XD" SHA256
3. tästä syntyy sotkuinen hash symbolijono.
4. vertaa symbolijonoa tiedoston kehittäjän jakamaan symbolijonoon. jos ne täsmäävät 100% olette molemmat saaneet sha256 arvon samasta tiedostosta. (hyvä muistaa että tämä ei tee tiedostosta 100% turvallista)

f) 1. tarkistaisin että reitti mitä pitkin netti tulee on kunnossa
2. ruuvimeisseliä ja verkkoliikenteen haistelu työkaluja.
3. tässä tilanteessa koulun it vastuuhenkilölle olisi hyvä tehdä ilmoitus

g) sovelluksessa ei ole edes turvapäivitysten ylläpitoa enää. muutamia haavoittuvuuksia mitkä voivat johtaa tietoturva riskeihin. suosittelisin käyttämään jotain muuta versiota sovelluksesta joka olisi turvallisempi ja saisi päivityksiä. mutta jos opettaja haluaa varmasti että se ladatan niin lataan sen silloin.

h) asiat jotka vaativat nimen omaisen suostumuksen ovat: uskonnollinen vakaumus, poliittiset mielipiteet, ammattiyhdistysliikkeen jäsenyys. perustiedot eivät vaadi nimenomaista suostumusta mutta vaativat käsittely perusteen. näitä tietoja ovat esim: nimitiedot, syntymävuosi ja ammatti. jos henkilö on kuollut tietosuojalaki ei päde. ja poikkeuksena kaikelle on että jos keräät tietoa vain itsellesi (kotitalouspoikkeus), mutta jos julkaiset kotitutkimuksesi missä vain tulevat tietosuojalait voimaan välittömästi.