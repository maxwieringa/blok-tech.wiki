# Technisch onderzoek

## Templating engine

### EJS

Embedded JavaScript (EJS) is een templating taal die het simpel maakt om javascript in html te schrijven.

#### Pros

* Er is niks veranderd aan de javascript.
* De EJS tags zijn duidelijk op te merken (<% %>).
* Debugging is makkelijker omdat je gewoon met javascript schrijft.
* Duidelijke documentatie.

#### Cons

* Je moet op elke regel javascript de EJS tags gebruiken.

#### Voorbeeld 

![Voorbeeld EJS](https://user-images.githubusercontent.com/51541543/77079092-c4ee1f80-69f7-11ea-8cf4-792bf9596926.png)

### Pug

Pug is een templating taal die elegante html maakt volgens veel developers.

#### Pros

* Code ziet er eleganter uit.

#### Cons

* Documentatie is niet heel duidelijk.
* Het schrijven met pug is heel erg wennen omdat er geen tags zijn.

#### Voorbeeld

![Voorbeeld Pug](https://user-images.githubusercontent.com/51541543/77080941-3af38600-69fa-11ea-8ef5-be07bfb44691.png)

### Handlebars

Handlebars is een templating engine die net tussen pug en EJS zit qua gebruik. Het is net anders dan normaal javascript maar de tags zijn er nog wel inplaats van bij pug.

#### Pros 

* Veel documentatie.
* Maakt gebruik van normale html tags.

#### Cons

* De javascript is niet hetzelfde en moet wennen aan gebruik ervan.

#### Voorbeeld
![Voorbeeld Handlebars](https://user-images.githubusercontent.com/51541543/77082050-d89b8500-69fb-11ea-87c0-0e5409970f3c.png)

### Conclusie

Ik ga EJS gebruiken want het is voor mij het makkelijkste om te gebruiken aangezien er niks veranderd aan de javascript en html.