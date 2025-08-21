 Django-sovelluksen tuotantoympäristö Debianille.
Django-sovelluksen tuotantoympäristö poikkeaa sovelluskehityksen aikaisesta ympäristöstä, jossa ei ole riittävää suojausta vihamielistä käyttäjää ajatellen.  Seuraavass kuvassa on periaatekaavio tuotantoympäristössä käytettävistä palvelimista ja palveluista.

[Django debian tuotantoympäristön periaatekaavio](https://github.com/user-attachments/files/21916948/Django.debian.Diagram.drawio)

**NGINX** on web-palvelu, joka toimii edustapalvelimena ja näkyy sekä internet- käyttäjälle, että lähiverkon ja langattoman verkon käyttäjälle. Django sovelluksen tietokantana toimii **PostgreSQL**-tietokantapalvelu, jossa säilytetään sovelluksen muutuvia tietoja. **Gunicorn** on web-palvelu. joka luo yhteyden Django-sovellukseen. Käyttäjät muodostavat yhteyden NGINX-palvelimeen, joka ohjaa liikenteen Gunicorn:lle. Tarvittaessa edustaplavlelimella voidaan ottaa käyttöön HTTPS-protokolla, jolloin liikenne työasemien ja palveliminen välillä saadaan salattua. Gunicorn-Django-PostSQL-liikienne voidaan jättää salaamatta, koska se tapahtuu ainoastaan koneen sisäisenä liikenteenä.


