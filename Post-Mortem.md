#Rapport, post-mortem
Rapporten för det här arbetet ska vara i en post-mortem form. Fokus ligger på att identifiera dina erfarenheter av arbetet, de kan vara positiva eller negativa men du ska analysera hur du arbetar med dessa så att de kan undvikas eller upprepas. Du behöver alltså skriva mer än att X gick bra och Y gick dåligt. Rapporten ska innehålla följande delar.

##Titel
##Inledning
Här beskriver du kortfattat arbetets syfte/mål, arbetssätt, genomförande.
Vad är det för något du ska utveckla, berätta om din inspiration och ideer.

Arbetets syfte var att skapa något som använde sig av GUI, grafisk användargränssnitt. Mitt mål var att skapa ett spel och jag kom fram till att jag skulle göra ett pong spel. Först gjorde jag en planering, sedan började jag arbeta på mitt projekt och i början var jag lite förvirrad. Jag tänkte iallafall att jag skulle skapa ett spel som fungerade någorlunda och det var mitt mål.

##Bakgrund
* Här beskriver du den teknik du har använt och motiverar detta.
* Berätta om ditt planeringsarbete.
* Redovisa din planering och dess delar.

Teknikerna jag har använt är "Keyevents" för att ändra hastigheten på rektanglarna osv. Keyevent kan användas till att göra så att något sker när en viss knapp trycks. Jag har ändrat i update för att få rektanglarna att röra sig mer "smooth", jag vet inte riktigt hur men jag anser att det blev lättare att styra rektanglarna. Jag ville också göra ett score system men det var inte riktigt så lätt eftersom att texten vart placerad under det grafiska gränssnittet. Därför tänkte jag att man istället kunde göra en ny GUI som höll reda på scores. Så jag gjorde en ny class som skulle starta när main kördes, classen skulle vara uppbygd av en GUI som endsat visade scores. Det gick inte så bra och jag kunde inte få minimum och maximium size att fungera. (använde setMinimumSize) Men det gick inte och fönstret laddades alltid in hoptryckt. Magnus kom med idén att jag skulle använda mig av titeln och displaya scoren där. Vilket förmodligen vore den smidigaste lösningen, då behövde jag istället uppdatera scorsen och displaya varje gång någon spelare får poäng vilket borde vara möjligt. Jag har ju redan placerat ut en p1score++ och p2score++ då bollen studsar mot kanten av spelplanen. Då är det ändå som är kvar att updatera scorsen och sedan förflytta scorsen till classen som displayar scores. Det borde ju gå att updatera poängen i Update classen och sedan flytta resultatet till display classen för att sedan få scorsen displayade som en titel. 

Min planering var att jag skulle fixa interaktionen mellan bollen och rektanglarna eftersom att den var lite hackig. Jag tycker att jag gjorde den bättre men jag är osäker ifall det är min inbillning eller ifall jag faktiskt gjorde det bättre. Sedan var det tänkt att jag skulle göra det möjligt att spela mot en bot och detta beslutade jag inte mig för att göra. Jag tänkte istället att jag skulle göra ett poängsystem eftersom att jag ansåg att det skulle vara lättare och leda till en bättre spelupplevelse.


##Positiva erfarenheter
Här beskriver du vad som har gått bra i ditt projekt och analyserar varför.

Jag tycker ändå att jag har lärt mig saker under detta projekt. Jag har också under mitt arbete försökt lösa problem och försökt hitta lösningar. Men jag har inte riktigt fått mina lösningar att fungera och därför har jag inte riktigt hunnit det jag hade velat. 

##Negativa erfarenheter
Här beskriver du det som du anser har gått mindre bra med ditt projekt och analyserar hur du kan undvika detta i framtida projekt.

Mycket har gått fel under detta projekt, jag hade glömt bort grejer och så hade jag också problemet att jag egentligen inte hade gjort något förutom planeringen 3 veckor innan uppgiften skulle varit klar. Jag vet fortfarande inte riktigt vad som hände eller varför så mycket tid försvann men så kan det gå. 

##Sammanfattning
* Här redovisar du dina slutsatser, erfarenheter och lärdomar. 
* Reflektera över din produkt och dess/dina utvecklingsmöjligheter.
* Vad kan vidareutvecklas och finns det utrymme att bygga vidare på projektet.
