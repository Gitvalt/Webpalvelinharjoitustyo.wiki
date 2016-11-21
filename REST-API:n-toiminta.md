<h1>HUOM!. Koulun palvelin ei tue mod_review moduulia, jota apin käytämiseen tarvittaisiin. Käyttäkää php-connect.php sisällä olevia koodeja sivuston luomiseksi.</h1>

Cookie["user"] tulee sisältämään käyttäjän username.

Apia voidaan demonstroida luommalla php-sivu joka palauttaa vain tiettyjä arvoja ja näitä arvoja haettaisiin ajaxilla.
esim. user-events.php voisi palauttaa käyttäjän tapahtumat.

Tapahtumat voitaisiin hakea ajaxilla: ajax -> user-events.php -> palauttaa tapahtumat responsen sisällä.

<hr>


<b>Sinun on laitettava kaikkiin paitsi login komentoon palvelimelta haettu API-key.</b>
<img src="https://github.com/Gitvalt/Webpalvelinharjoitustyo/blob/master/dokumentaatio/kuvia/api-kaytto-3.PNG" alt="esimerkki2"/>

<table>
<tr><td>Siirtyvä data</td><td>Tiedon siirtosuunta</td><td>REST API</td></tr>
<tr><td>POST, ./API/login/{username}, data:{password}</td><td>-- ></td><td>Palvelin</td></tr>
<tr><td>200, "Token created", data:{token}</td> <td> < -- </td><td>Palvelin</td></tr>
<tr><td>{GET | POST | PUT | DELETE }, {url} + "apikey={apikey}", data:{data}</td><td>-- ></td><td>Palvelin</td></tr>

</table>


<h1>Rest apin toiminta</h1>
Rest api käyttää 4 kaikista yleisintä http metodia tietojen hallitsemiseksi: <i>GET</i>, <i>POST</i>, <i>PUT</i>, <i>DELETE</i>.

<ul>
 <li>GET = Hae tietoa</li>
 <li>POST = Lisää tietoa</li>
 <li>PUT = muuta olemassa olevaa tietoa</li>
 <li>DELETE = Poista tietoa</li>
</ul>


Kun selaimella haetaan ..projektiurl/API/<i>kohde</i> ottaa palvelin selaimen urlissa olevan kohteen ja riippuen metodista, jolla kohdetta haetaan tekee api tiedolle jotain. 

Esimerkiksi selaimella hakemalla ../API/users/<i>username</i> tunnistaa palvelin urlista käyttäjän nimen ja koska sivua yritettiin katsoa selaimella yritetään suorittaa GET metodilla käyttäjän hakeminen. 


.htaccess tiedosto lukee annetun urlin ja reitittää käyttäjän apin index.php tiedostoon, jonka urliin on lisätty käyttäjän nimi.

.../Webpalvelinharjoitustyo/API/users/username

-->

.../Webpalvelinharjoitustyo/API/index.php?type=user&index=username

Tällöin index.php tunnistaa GET metodilla lähetetyn tiedon ja suorittaa haun mysql-tietokannasta.
Tämän jälkeen index tulostaa json tyyppisellä muodolla vastauksen.<br>
(200 | 400 | 404, <i>viesti</i>, <i>data</i>)<br>
<ul>
 <li>200 = onnistui</li>
 <li>404 = virhe</li>
 <li>400 = tietoa ei löydy</li>
</ul>

Jos lähettäisimme tietoa POST -metodilla samaan osoitteeseen, niin ohjelma tunnistaisi sen komentona "lisää käyttäjä".
"PUT" -metodilla lähetetyt tiedot olisivat "muuta käyttäjän tietoja" ja "DELETE" olisi "poista käyttäjä".

Esimerkki GET-komennolla saadusta vastauksesta:
 <img src="https://github.com/Gitvalt/Webpalvelinharjoitustyo/blob/master/dokumentaatio/kuvia/api-kaytto-2.PNG" alt="esimerkki"/>