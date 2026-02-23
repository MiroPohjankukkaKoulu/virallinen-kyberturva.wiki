a) tallenna asiat aina kolmeen fyysisesti mahdollisiman toisistaan riippumattomaan järjestelmään (vähintään)

b) 

c) portteja on aina auki kun käytät windowsia ellet ole tehnyt koneestasi tiilis kiveä eli sulkenut jokaista porttia. portteja on 0-65535 välillä. hyvin tunnettuja portteja ovat 0-1023 nämä ovat systeemi palveluiden. rekisteröityjä portteja ovat 1024-49151, nämä ovat tiettyjen ohjelmien. muuttuvia portteja on 49152-6535, nämä ovat väliaikaisia portteja. hyökkääjät voivat käyttää  teoriassa kaikkia avoimia portteja mutta on portteja joiden avulla he voivat saavuttaa täyden järjestelmä kontrollin helpommin kuin toisilla. kuitenkin jos kaikki portit ovat kiinni se ei voi olla yhteydessä internettiin, ainakaan os järjestelmän tasolla eli ring nollassa.
portteja käytetään monien eri sovellusten samanaikaiseen viestintään verkon yli käyttämällä vain yhtä verkon ip osoitetta. eli ip osoitteella ohjataan data paketit oikeaan fyysiseen laitteeseen ja porttien avulla paketit jaetaanoikeille sovelluksille. eli kannttaa selvittää mitä portteja oikeasti tarvitsee ja sulkea muut, tämä vaikeuttaa käyttöä mutta lisää turvallisuutta.

d) tätä ei tarvinnut tehdä

