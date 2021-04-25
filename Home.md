2021-02-05
Idag har jag skapat databasen. När jag gjorde detta insåg jag att mitt ER-diagram inte var helt optimalt, till exempel hade jag en relationstabell mellan users och groups men eftersom en user bara kan ha en grupp så behövs ingen relationstabell (tror jag). Sedan gjorde jag också mappstrukturen samt formuläret för när man ska göra en annons. Mitt problem är bara att jag inte vet hur jag ska göra för att användaren ska kunna välja en bild som sedan visas på hemsidan. Min tanke var att göra det via url till bilden men kom på att jag inte kommer ha bilden i mina mappar så jag kanske kan göra det via en bild som finns på google images men jag vet inte hur man gör i så fall och det är också kanske inte helt optimalt. Kommer behöva fråga om detta nästa lektion.


2021-02-12
Idag har jag gjort så att man kan lägga till annonser med hjälp av en helper function i den nya filen model.rb, jag har alltså lagt till CREATE funktionen av CRUD-modellen. Det som har varit svårt är att förstå hur jag ska länka funktionen i routen, speciellt när den ligger i ett annat dokument, detta fick jag dock hjälp med. Nästa gång ska jag göra så att man kan se de annonser som finns på en sida samt om jag hinner kommer jag göra så att man kan uppdatera en annons, jag tror dock att det är bättre att göra detta när jag har skapat användare eftersom jag annars måste gå tillbaka och ändra allt sen.


2021-02-12
Idag har jag inte hunnit göra jättemycket då mitt fokus legat på att göra så att användaren kan ladda upp en bild på sidan, detta har dock inte lösts än. Nästa gång ska jag fixa detta och sedan displaya alla annonser på en sida och kanske hinner jag göra någon av update eller delete funktionerna.

2021-03-05
Idag har jag äntligen fixat problemet och nu kan man skapa en annons. Nästa steg är att göra så att alla annonser visas på hemsidan och sedan tror jag att jag måste göra inlogg, för att det inte ska bli så mycket kod att anpassa.

2021-03-12
Idag har jag dels gjort en index-sida (startsidan) där man kan se alla annonser, här måste jag dock ändra så det blir bra med css. Jag har även implementerat både logga in och skapa användare funktionerna med enkel felhantering där man skickas till en ny sida där den berättar felet varpå man kan klicka "försök igen" och komma tillbaka till den sidan man var på. Nästa gång ska jag ändra CREATE-delen av CRUD så att även user_id läggs till så att man kan se vem som skapade annonsen och kontakta den personen. Efter detta ska jag fortsätta på CRUD.

2021-04-23
Idag har jag äntligen fixat mina bilder, detta har jag gjort genom att använda tillägget fileutils och kopiera in filen på projektmappen. Filnamnet är random och skapas innan filen kopieras in genom tillägget securerandom. Dessutom har jag gjort css på förstasidan och nu kan jag äntligen gå vidare.

2021-04-24
Idag har jag gjort Update och Delete funktionerna så nu har jag alltså hela CRUD på annonserna. Dessutom har jag jobbat en del med CSS så att sidan blir översiktlig. Jag har även gjort en profil-sida där man kan se sina egna annonser och ändra eller ta bort dom. Det som var jobbigt idag är att jag upptäckte att login inte funkade som det skulle då user_id inte lagrades i Sessions, detta var då jag hade en funktion för mycket, när jag tog bort denna funkade det. Det jag ska göra härnäst är att göra topics, så att jag får in en många till många relation och sedan ska jag implementera groups för users, så att admins ska kunna ta bort de users som inte följer användarpolicyn.

2021-04-25
Idag så gjorde jag de tre relationstabellerna som är planerade för detta projekt, alltså user_to_group, ad_to_user och ad_to_category. Detta tog lång tid då det innebar en massa erromeddelanden. Jag har gjort en user till admin och under kompletteringstiden har jag tänkt göra så att denna kan hantera andra users och även promota dom till admins. Dessutom ska users själv kunna redigera sitt konto, såsom att ändra lösenord eller mobilnummer. Man ska även kunna klicka på en ad för att kunna se vem som skapat den och kontakta den personen, detta är dock längst ner på min prioriteringslista. Jag ska också fixa så att mina routes följer RESTFUL routes och jag ska fixa Yardoc-dokumentationen.

