Kansan muisti ry lähti kisaamaan [Datademon](http://www.datademo.fi/)
ensimmäiselle kierrokselle ehdottamalla
[Kansan muisti -sivuston](http://www.kansanmuisti.fi/) sisällön
tuomista siistittyyn ja dokumentoituun REST-rajapintaan. 2000€ rahoituksen
motivoimana rajapinta saatiinkin julkaisukuntoon. Tarjolla on
ajantasaista dataa mm. kansanedustajista, puolueista, täysistunnoista,
sosiaalisesta mediasta ja valiokunnista. Kansan muisti lisäksi jalostaa
datasta arvioita kansanedustajien aktiivisuudesta ja mielenkiinnon aiheista
eduskunnassa ja mediassa. Kaikkea tarjolla olevaa tietoa ei olekaan edes
saatu vielä itse sivuston hyödynnettäväksi.

REST-rajapinnan toteutus on myös osa Kansan muisti -sivuston kakkosversion
kehitystyötä. Uudessa versiossa sivusto pyöriikin pääasiassa rajapinnan
päällä, eli syömme omaa lääkettämme. Rajallisista resursseista johtuen
rajapinta oli kuitenkin osin puutteellinen ja paikoin hankala käyttää
muihin kuin sivuston tarkoituksiin. Datademon ansiosta rajapinnasta
saatiinkin aikaisempaa yleiskäyttöisempi.

Kansan muisti -sivusto on toteutettu
[Django](http://www.djangoproject.com/)-alustalla, ja REST-rajapinta tämän
[Tastypie](http://tastypieapi.org/)-laajennoksella. Tastypien olemassa
olevat dokumentointityökalut eivät kuitenkaan taipuneet kaikkiin tarpeisiimme,
joten kirjoitimme oman kevyen dokumentointijärjestelmän hyödyntäen
[apidoc.js](http://apidocjs.com/)-työkalua. Tämä yhdistelmä mahdollistaa
rajapinnan kaikkien kutsujen, parametrien ja palautuskenttien [dokumentaation](http://dev.kansanmuisti.fi/static/api_v1_doc/index.html).

Koko projektin lähdekoodi on [saatavilla avoimena lähdekoodina](https://github.com/kansanmuisti/kamu/).