# Bevislabbet

Bevislabbet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://bevislabbet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/bevislabbet

> Klurig matteutmaning för dig som vill mer: figurtal och mönster med algebra, bevis om udda och jämna tal, motexempel och visuella bevis. Åk 7–9.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Klurig matteutmaning för dig som vill mer: figurtal och mönster med algebra, bevis om udda och jämna tal, motexempel och visuella bevis. Åk 7–9.

![Bevislabbet](https://www.skolappar.org/images/7812b239afb3258245b2b658ddc82371.png)

**Spela:** https://bevislabbet.skolappar.org · **På Skolappar:** [skolappar.org/app/bevislabbet](https://www.skolappar.org/app/bevislabbet) · öppen källkod (MIT)

## Om appen

Bevislabbet är en matteutmaning i resonemang och bevis för elever i åk 7–9 som tycker att vanliga uppgifter är för lätta. Först utforskar du mönster och figurtal och skriver en egen formel med algebra. Appen godkänner alla formler som stämmer och visar sedan andra sätt att se samma figur. Sedan bygger du bevis steg för steg, till exempel att summan av tre heltal i följd alltid är delbar med 3. Du hittar motexempel i ett labb där du testar egna tal, och du ser visuella bevis för summor som 1 + 3 + 5 + … och 1 + 2 + … + n. Varje station klättrar från nivå 1 (åk 7–8) via nivå 2 (åk 9) till Kluring. Det finns ledtrådar i tre steg och en förklaring efter varje svar. Appen tränar Lgr22:s mönster och generella uttryck, variabler i algebraiska uttryck, talens egenskaper och problemlösningsstrategier – utan konto, reklam eller klocka.

## Läroplanen

Bevislabbet följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 7–9 – Taluppfattning och tals användning:** Reella tal och deras egenskaper samt talens användning i matematiska situationer. (MA.7-9.1.1)
- **Matematik, åk 7–9 – Algebra:** Variablers användning i algebraiska uttryck, formler, ekvationer och funktioner. (MA.7-9.2.2)
- **Matematik, åk 7–9 – Algebra:** Mönster i talföljder och geometriska mönster samt hur de konstrueras, beskrivs och uttrycks generellt. (MA.7-9.2.4)
- **Matematik, åk 7–9 – Problemlösning:** Strategier för att lösa matematiska problem i olika situationer och inom olika ämnesområden samt värdering av valda strategier och metoder. (MA.7-9.6.1)

## Om Skolappar

Bevislabbet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Bevislabbet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

## Stationer

1. **Figurtal** – bläddra mellan nio växande mönster (tändstickor, plattor, ramar, trappor) och öka figurnumret; sedan
   förutsäga figur 10–100, arbeta baklänges (”vilken figur har 205 stickor?”) och avgöra om en figur kan ha exakt N.
2. **Formelbyggaren** (utmaningen med flera vägar) – skriv en formel för figur n med en formelknappsats. Appen testar
   den på figur 1–8: varje formel som stämmer är rätt. Sedan visas andra sätt att se samma figur, färglagda
   (t.ex. ramen som 4n + 4, 4(n + 1), 2(n + 2) + 2n och (n + 2)² − n²).
3. **Bevisbyggaren** – bygg ett bevis av stegkort i rätt ordning; två fällkort per påstående (ett exempel i stället för
   bevis, samma bokstav för två tal, räknefel med parenteser) med en förklaring av just det misstaget. 15 påståenden.
4. **Motexempeljakten** – ett labb där man testar egna tal mot ett påstående, fäller det med ett motexempel eller säger
   att det alltid stämmer och väljer förklaringen som är ett bevis. 24 påståenden, t.ex. n² + n + 41 (motexempel n = 40)
   och 2ⁿ − 1 för primtal n (motexempel n = 11).
5. **Bildbevis** – 1 + 3 + 5 + … som kvadrater och 1 + 2 + … + n som en halv rektangel, med reglage; sedan stora summor,
   summor från mitten och baklänges.
6. **Blandat prov** – 8 frågor ur en bank på 25, med förklaring av varje fel svar.

## Upplägg

- Varje station börjar med en modell att utforska eller ett genomgånget exempel, sedan en omgång på 5–8 uppgifter.
- Nivåstege: Nivå 1 (åk 7–8) → Nivå 2 (åk 9) → **Kluring** (gymnasiesmak). Två rätt i rad på första försöket ger nivå upp,
  en uppgift som missas två gånger ger nivå ner. Högsta nivå visas på resultatet och på startsidan.
- Ledtrådar i tre steg (knuff → metod → ett steg på vägen), aldrig svaret direkt. Rätt på första försöket ger en stjärna,
  utan ledtråd en till. Missade uppgifter kommer tillbaka senare i omgången. Inga klockor.
- Efter varje svar: varför (resonemanget), och vid fel en förklaring av det typiska misstaget.
- Varje resultat slutar med ”Det här kan du nu” kopplat till Lgr22.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
