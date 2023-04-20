* [Introductie](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#introductie)
* [Website keuze](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#website-keuze)
* [Prestatieproblemen](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#prestatieproblemen)
* [Metrics](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#metrics)
* [Aanbevelingen](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#aanbevelingen)
* [Diagnostische gegevens](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#diagnostische-gegevens)
* [Hoe kan ik dit verbeteren](https://github.com/kosterm14/performance-matters-performance-audit/wiki/Audit#hoe-kan-ik-dit-verbeteren)

## Introductie
We kregen de opdracht een Performance Audit te doen op een bestaande website. Ik gebruikte hierbij [PageSpeed Insights](https://pagespeed.web.dev/) om de audit (test/beoordeling) te doen en documenteerde zowel de bevindingen als potentiële verbeterpunten.

## Website keuze
Ik heb ervoor gekozen de audit te doen op mijn eigen website in plaats van een overige generieke website. Ik doe dit omdat ik het gevoel heb zo meer te leren van de feedback die ik zal krijgen. Deze verbeterpunten zullen dan ook echt toegepast kunnen worden in plaats van dat ik een hele audit doe op een andere website die er niks mee gaat doen. De website waarop ik de audit ga doen is mijn recentste website voor Visual Thinking. Deze website is [hier](https://visualthinking.cyclic.app/) te vinden.

De mobiele testresultaten zijn [hier](https://pagespeed.web.dev/analysis/https-visualthinking-cyclic-app/jo9lz4upwf?form_factor=mobile) te vinden

De desktop testresultaten zijn [hier](https://pagespeed.web.dev/analysis/https-visualthinking-cyclic-app/jo9lz4upwf?form_factor=desktop) te vinden

## Prestatieproblemen
Zoals hieronder te zien is scoort mijn website redelijk hoog wat betreft toegankelijkheid, praktische tips en SEO. Op het punt van prestaties zijn er scores te zien van 83 en 91. Dit zijn ook redelijk hoge scores maar dit zijn potentiële verbeterpunten. Deze prestaties zijn te verbeteren door de metrics in het volgende kopje te verbeteren.

**Mobiel:**

![image](https://user-images.githubusercontent.com/61830362/233497213-9d760ea4-e035-4c1a-8953-597e4d406620.png)

**Desktop:**

![image](https://user-images.githubusercontent.com/61830362/233497249-68cb6279-9f33-48d9-a7b0-6592a8ec713b.png)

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

![image](https://user-images.githubusercontent.com/61830362/233494507-c588e6e4-f281-455c-ac4e-91332a286529.png)

**Desktop:**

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

- Aanbevelingen:

Het grootste gedeelte van mijn aanbevelingen gaan over mijn afbeeldingen. Ik kan 128.10s besparen als ik ervoor zorg dat mijn afbeeldingen in het juiste formaat geleverd worden. Ook kan ik 43.05s besparen door gebruik te maken van .webp/.avif in plaats van .png/.jpeg

![image](https://user-images.githubusercontent.com/61830362/233498477-06434614-1c87-4d96-9eab-02a56495c194.png)

![image](https://user-images.githubusercontent.com/61830362/233498512-93de59e4-10b8-41b8-b82f-3460f3044b1a.png)

- Diagnostische gegevens:

Omdat ik op mijn website voornamelijk gebruik maak van weblettertypen moet ik ervoor zorgen dat tekst zichtbaar blijft tijdens het laden van deze fonts. Dit kan ik doen door de css-functie `font-display` te gebruiken. Ook moet ik ervoor zorgen dat mijn afbeeldingen een standaard `width` en `height` hebben.

![image](https://user-images.githubusercontent.com/61830362/233498602-c2fbe8b0-7f6d-4c36-9837-330f40b575bc.png)

![image](https://user-images.githubusercontent.com/61830362/233498646-55e5302d-2a5d-47d8-a92d-9508220c677a.png)

- Praktische tips:

Ik kan mijn score van een 92 naar een 100 brengen door de error in mijn javascript op te lossen.

![image](https://user-images.githubusercontent.com/61830362/233499136-7055c21e-85c1-4dcb-9570-fff3168cf835.png)

- SEO:

Ik mis een metabeschrijving en kan door dit toe te voegen ook mijn SEO naar 100 brengen.

![image](https://user-images.githubusercontent.com/61830362/233499209-52447e9c-c64f-4a10-ac50-1ca30952dbec.png)
