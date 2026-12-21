# Lapuan Lepakot ry – Sivuston luovutus

## 1. Yleiskuvaus

Lapuan Lepakot ry:n verkkosivusto esittelee salibandyseuran toimintaa. Sivuston tarkoituksena on tarjota kävijöille tietoa seurasta, otteluista, harjoituksista ja ilmoittautumisesta.

Sivusto on toteutettu HTML-, CSS- ja JavaScript-tekniikoilla.

**Verkkosivusto:**  
https://nikke045.github.io/web.tite26/

## 2. Sivuston rakenne

Sivusto koostuu neljästä pääsivusta:

`index.html` – Etusivu ja seuran esittely.
`listing.html` – Ottelut ja tulokset.
`contact.html` – Harjoitukset ja yhteystiedot.
`about.html` – Ilmoittautuminen ja lisätietoja mukaan liittymisestä.

Muita tärkeitä tiedostoja:

`style.css` – Sivuston ulkoasu ja responsiivisuus.
`favicon.svg` – Sivuston kuvake.
`404.html` – Virhesivu

## Vertaiskäyttäjätestien palaute ja korjaukset

Sivustoa testasi neljä kurssikaveria. Testit tehtiin tietokoneella ja mobiililaitteilla eri selaimilla. Palautteissa nousi esiin erityisesti yhteystietojen löydettävyys, otteluiden lisätietojen näyttäminen, mobiilinäkymän taulukko sekä ilmoittautumislomakkeen sijainti ja vahvistusviesti.

### Havaitut ongelmat

1. **Seuran osoitteen ja yhteystietojen löytäminen**
    Testaajien oli vaikea löytää seuran osoitetta ja muita käytännön tietoja.
    Tiedot löytyivät vasta Harjoitukset-sivulta etsimisen jälkeen.

2. **Otteluiden lisätietojen näkyvyys**
    Ottelun lisätiedot avautuivat sivun alaosaan, eikä käyttäjä aina huomannut niiden avautumista.
    Osa testaajista luuli aluksi, ettei Näytä tiedot -painike toiminut.

3. **Ottelutaulukon mobiilikäyttö**
    Ottelutaulukko ei mahtunut kokonaan kapealle näytölle.
    Painikkeiden näkeminen vaati vaakasuuntaista vierittämistä.

4. **Ilmoittautumislomakkeen sijainti ja vahvistus**
    Osa testaajista etsi lomaketta Ilmoittaudu-sivulta, vaikka lomake oli Harjoitukset-sivulla.
    Lomakkeen lähettämisen jälkeinen vahvistus ei ollut riittävän selkeä.

5. **Etusivun sisältö ja kuvat**
   
    Yhden testaajan mielestä etusivu vaikutti tyhjältä.
    Testaaja ehdotti kuvien lisäämistä, jotta sivuston urheiluseuraluonne tulisi paremmin esille.

### Tehdyt korjaukset ja muutokset

Ilmoittautumislomakkeen onnistumisviestiä parannettiin, jotta käyttäjä saa selvän ilmoituksen lähetyksen onnistumisesta.
Lomakkeen virheentarkistusta ja saavutettavuutta parannettiin.
Ottelusivun hakutoimintoa ja suodatusta kehitettiin.
Ottelulistaan lisättiin sivutus, jotta otteluita voidaan ladata lisää tarvittaessa.
Ottelutaulukon mobiilikäyttöä tarkasteltiin ja taulukolle lisättiin mahdollisuus vaakasuuntaiseen vierittämiseen pienillä näytöillä.

### Jatkokehityskohteet

Seuran osoite ja yhteystiedot voisi tuoda näkyvämmin etusivulle ja alatunnisteeseen.
Otteluiden lisätietojen avautumista voisi tehdä vielä näkyvämmäksi.
Ottelutaulukon voisi tulevaisuudessa muuttaa mobiilissa korttimuotoiseksi.
Ilmoittautumislomakkeen sijaintia ja sivujen välistä navigointia voisi selkeyttää.
Etusivulle voisi lisätä enemmän kuvia ja sisältöä.

### Yhteenveto

Testaajien mukaan sivusto oli selkeä ja helppokäyttöinen. Otteluiden hakeminen ja suodattaminen sekä lomakkeen virheentarkistus toimivat hyvin. Palautteen perusteella sivustoa kehitettiin erityisesti lomakkeen vahvistusviestin, otteluiden hakutoimintojen, sivutuksen ja mobiilikäytön osalta. Osa ehdotuksista jäi mahdollisiksi jatkokehityskohteiksi.