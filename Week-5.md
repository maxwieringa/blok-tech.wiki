# Technisch onderzoek

## Database

### MongoDB

MongoDB is een database wat alle data als een soort JSON document opslaat. Hierdoor is het gemakkelijk om mee te werken en overzichtelijk om te bekijken. 

![MongoDB data](https://docs.mongodb.com/manual/_images/crud-annotated-document.bakedsvg.svg)

MongoDB kan lokaal of online worden gehost. Het voordeel van lokaal hosten is dat je geen wifi nodig hebt om er in te werken. Het nadeel is dat de database ruimte opneemt op je computer. Als je MongoDB online host gebruik je MongoDB Atlas. Atlas is een DataBase as a Service (DBaaS) het voordeel aan online hosten is dat het geen ruimte in neemt op je computer. Nadelen zijn dat je wifi nodig hebt om er in te werken en heb je een tragere verbinding. Ik ga online de database hosten zodat mijn laptop meer ruimte overhoud.

Bron: [https://docs.mongodb.com/manual/introduction/](https://docs.mongodb.com/manual/introduction/)

### Mongoose

Mongoose is een Object Document Mapper (ODM). Met mongoose kan je een object benoemen met een schema die dan wordt gemapt wordt in een MongoDB document. Met schema's kan je gemakkelijk zeggen hoe je data eruit komt te zien. Mongoose maakt het makkelijker om met MongoDB te werken dankzij het maken van schema's. Een schema kan 10 verschillende SchemaTypes hebben:

1. String
2. Number 
3. Date
4. Buffer
5. Boolean
6. Mixed 
7. ObjectId
8. Array
9. Decimal128
10. Map  

Bronnen: [https://mongoosejs.com/docs/guide.html](https://mongoosejs.com/docs/guide.html)

[https://code.tutsplus.com/articles/an-introduction-to-mongoose-for-mongodb-and-nodejs--cms-29527](https://code.tutsplus.com/articles/an-introduction-to-mongoose-for-mongodb-and-nodejs--cms-29527)

## GitHub Flow

### Branch based workflow

Met Github werk je met verschillende branches. Vaak heb je een master branch, development branch en feature branches. De feature branches werken een paar mensen of één persoon aan en wordt er gewerkt aan één feature. De development branch werk je aan wanneer je klaar bent met de features en alles bij elkaar aan het zetten bent. De master branch wordt aangepast wanneer alles af is en er een nieuwe versie kan worden gemaakt.

### Pull request

Een pull request is een manier om ervoor te zorgen dat de code waaraan je werkt kan worden nagekeken en als alles goed is, kan je code 'mergen' met een andere branch. Wanneer je een pull request gemaakt hebt moet je code worden nagekeken door andere mensen zodat je eventuele fouten kan verbeteren zodat het daarna kan 'mergen' met een branch.

### Merging

Wanneer je code gecheckt is kan je deze mergen met de development branch of de master branch. Wanneer je iets hebt gemerged heb je de code wat je hebt toegevoegd of verwijderd in de development branch of master branch gezet.

### Waarom zou je een project forken?

Wanneer je een project forkt maak je een persoonlijke versie van het project. Wanneer je een project geforket hebt kan je aanpassingen maken zonder dat de andere persoon het door heeft en er last van kan hebben. Wanneer je aanpassingen maakt waarvan je denkt dat de andere persoon het gebruiken kan heb je de mogelijkheid om pull requests te maken zodat de persoon deze kan bekijken. 

Bron: [https://guides.github.com/introduction/flow/](https://guides.github.com/introduction/flow/)