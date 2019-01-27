## 2018-12-06

### Vad har gått bra? 
Idag jag skissat färdigt i Adobe XD. Jag har även skapat filstrukturen för min hemsida.

### Problem?
Inga problem hittills, det var lätt för mig att komma på idéer och jag visste hur jag skulle utföra dem.

### Vad ska jag göra nästa gång?
Jag ska börja med boilerplate och sedan designa index.html för mobil.'

## 2018-12-20

### Vad har gått bra? 
Jag har varit väldigt produktiv idag. Jag har en helt funktionell filstruktur som använder stasis och jag har lärt mig hur man startar en live-server som uppdaterar stasis live. Jag gjorde några förbättringar till skissen och gjorde klart index.html för mobil.

### Problem?
Jag har haft lite problem med centrering. Problemet är att mina texter/bilder inte centrerade på samma sett beroende på vilka dimensioner mobilskärmen har. Jag tror att en del av problemet ligger i att jag använd px istället för % på vissa ställen. Jag använde även "transform(translate)" vilket även kan orsaka problemet. 

### Vad ska jag göra nästa gång?
Jag ska försöka åtgärda problemet ovanför. Utöver det ska jag börja utveckla kalender.html.

## 2019-01-10

### Vad har gått bra? 
Jag lyckades fixa problemet med centrering på index.html. Jag började även med kalender delen.

### Problem?
Inga stora problem mer än att kalenderluckorna hamnar ovanför sidan.

### Vad ska jag göra nästa gång?
Jag ska försöka åtgärda problemet ovanför. Utöver det ska jag fortsätta utveckla kalender.html.

## 2019-01-17

### Vad har gått bra? 
Jag har lyckats fixa så att luckorna hamnar på rätt plats oavsett mobil enhet, kalender delen är därmed mestadels klar. Det som är kvar är Javascriptkoden.

### Problem?
Javascripten har jag börjat lite smått med och jag har ett problem. Eftersom jag använder mig av stasis och layout så kan jag inte linka till js documentet på samma sida som jag skriver "onclick" osv. Detta gör att jag inte får någon syntax-highlight osv. Det gör det väldigt svårt att skriva.

### Vad ska jag göra nästa gång?
Jag ska försöka åtgärda problemet ovanför. Utöver det ska jag fortsätta utveckla kalender.html. kanske börja implementera minigamet.

## 2019-01-23

### Vad har gått bra? 
Jag jobbade inte så länge, det var ungefär 30 min hemma. Jag stilade index sidan och la till en instruktionstext.

### Problem?
Inga problem då jag visste vad jag skulle göra och hur jag skulle göra det.

### Vad ska jag göra nästa gång?
Jag ska försöka åtgärda problemet göra klart kalender.html om det går, det är en rätt så komplicerad sida javascriptmässigt så får se om det går att bli klar.

## 2019-01-24

### Vad har gått bra? 
Väldigt produktiv lektion. Jag implementerade all javascript som krävs på kalendersidan, det som återstår nu är att ge luckorna unikt innehåll. Med hjälp av Davids hjälp lärde jag hur man kan skriva ut et javascript event i consolen för att få reda på information som kan hjälpa en att utveckla.

### Problem?
Inga stora problem, jag tyckte att jag hade väldigt bra flyt i dagens lektion.

### Vad ska jag göra nästa gång?
Jag ska försöka få in unikt innehåll i alla luckor om jag har tid och i mån av tid även implementera minigamet.

## 2019-01-26

### Vad har gått bra? 
Jag lyckades skapa unikt innehåll i alla luckor genom att skapa en If-sats som kollar om event.target.id == "1", på det sättet kan man göra saker som bara kommer att ske för lucka 1.

### Problem?
Största problemet jag stötte på var att jag nu har 24 If-satser, det blev ganska mycket upprepad kod. Min kalender är lite felaktig på sättet att man kan öppna sista luckan direkt, jag vill försöka att förhindra det. 

### Vad ska jag göra nästa gång?
Främst börja med desktop-mode. Jag ska även försöka fixa så att kalendern blir kronologisk. För att göra det tänker jag att jag skapar er variabel i, som ökas till nästa event.target.id varje gång man klickar på en lucka. Säg att man klickar på lucka 1, då i = 1, så ändras i till 2. På detta sättet måste man öppna dem i ordning.

## 2019-01-27

### Vad har gått bra? 
Jag minskade mängden upprepad kod och lyckades göra så att luckorna måste öppnas i ordning. Jag gjorde ungefär som jag skrev i förra inlägget förutom att jag kapade ner på en del av den upprepande koden.

### Problem?
Jag hade ett jättejobbigt problem som var att jag inte kunde jämföra event.target.id(en string) med en variabel(integer). Jag löste detta genom att skriva variabel.toString(), det funkar helt okej. Under detta passet bestämde jag mig även för att inte inkludera minigamet som från början var planen. Anledningen är helt enkelt att jag inte har tid.

### Vad ska jag göra nästa gång?
Det blir ingen nästa gång :(


