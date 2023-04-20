* [Introductie](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#introductie)
* [Website keuze](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#website-keuze)
* [Metrics](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#metrics)
* [Aanbevelingen](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#aanbevelingen)
* [Diagnostische gegevens](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#diagnostische-gegevens)
* [Hoe kan ik dit verbeteren](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#hoe-kan-ik-dit-verbeteren)

## Introductie
We kregen de opdracht een Performance Audit te doen op een bestaande website. Ik gebruikte hierbij [PageSpeed Insights](https://pagespeed.web.dev/) om de audit (test/beoordeling) te doen en documenteerde zowel de bevindingen als potentiële verbeterpunten.

## Website keuze
Ik heb ervoor gekozen de audit te doen op mijn eigen website in plaats van een overige generieke website. Ik doe dit omdat ik het gevoel heb zo meer te leren van de feedback die ik zal krijgen. Deze verbeterpunten zullen dan ook echt toegepast kunnen worden in plaats van dat ik een hele audit doe op een andere website die er niks mee gaat doen. De website waarop ik de audit ga doen is mijn recentste website voor Visual Thinking. Deze website is [hier](https://visualthinking.cyclic.app/) te vinden.

## Metrics
Ik heb de volgende metrics geanalyseerd:
### First Contentful Paint (FCP)

Eerste weergave met content (FCP) geeft de tijd aan waarbinnen de eerste tekst of afbeelding wordt weergegeven.

**Mobiel:**
- 2.8s

**Desktop:**
- 0.8s

### Largest Contentful Paint (LCP)

Grootste weergave met content (LCP) geeft het tijdstip aan waarop de grootste tekst of afbeelding is weergegeven.

**Mobiel:**
- 2.8s

**Desktop:**
- 1.4s

### Total Blocking Time (TBT)

Som van alle perioden tussen Eerste tekenbewerking met content (FCP) en Tijd tot interactief, als de taaklengte langer duurt dan 50 ms, aangegeven in milliseconden.

**Mobiel:**
- 0ms

**Desktop:**
- 0ms

### Cumulative Layout Shift (CLS)

Cumulatieve indelingsverschuiving (CLS) meet de beweging van zichtbare elementen binnen de viewport.

**Mobiel:**
- 0.169

**Desktop:**
- 0.096

### Speed Index (SI)

Snelheidsindex laat zien hoe snel de content van een pagina zichtbaar is.

**Mobiel:**
- 3.3s

**Desktop:**
- 1.5s

**Mobiel:**

De mobiele testresultaten zijn [hier](https://pagespeed.web.dev/analysis/https-visualthinking-cyclic-app/jo9lz4upwf?form_factor=mobile) te vinden

![image](https://user-images.githubusercontent.com/61830362/233494507-c588e6e4-f281-455c-ac4e-91332a286529.png)

**Desktop:**

De desktop testresultaten zijn [hier](https://pagespeed.web.dev/analysis/https-visualthinking-cyclic-app/jo9lz4upwf?form_factor=desktop) te vinden

![image](https://user-images.githubusercontent.com/61830362/233495191-0d22f957-442a-4f91-a61b-1b1bedb80b2e.png)

## Aanbevelingen
De aanbevelingen die ik kreeg waren over het algemeen hetzelfde voor beide formaten. De twee grootste, en eigenlijk ook de enige twee die een beetje een impact maakte op de laadtijden, waren voor allebei:

1. Geef afbeeldingen het juiste formaat
2. Lever afbeeldingen in moderne indelingen

**Mobiel:**

![image](https://user-images.githubusercontent.com/61830362/233495999-fdfa6db1-d587-434c-8f4b-134b42f76b00.png)

**Desktop:**

![image](https://user-images.githubusercontent.com/61830362/233496048-6f605bbc-30b2-4bcd-92e8-5b750ba4d112.png)

## Diagnostische gegevens
Ook de diagnostische gegevens waren over het algemeen gelijk tussen de twee formaten. De vier grootste zijn:

1. Vermijd enorme netwerkpayloads
2. Lever statische items met een efficiënt cachebeleid
3. Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van weblettertypen
4. Afbeeldingselementen hebben geen expliciete width en height

**Mobiel:**

![image](https://user-images.githubusercontent.com/61830362/233496127-cf9259b0-9abe-4e42-876d-a21053cdbb96.png)


**Desktop:**

![image](https://user-images.githubusercontent.com/61830362/233496191-0d2c47d0-7728-46b4-8693-9ae357788844.png)

## Hoe kan ik dit verbeteren