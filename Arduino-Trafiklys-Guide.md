# Udstillingsmodel af Ardurino Trafiklys
* En ekstern powerbank skal tilsluttes for at aktivere modellen.

# Stop for rødt!
Har du nogensinde undret dig over, hvordan et trafiklys egentlig virker? Det, der måske virker som noget helt almindeligt, er faktisk en lille computer, der følger en bestemt rækkefølge af instruktioner. I dag skal vi dykke ned i, hvordan du selv kan bygge og programmere dit eget trafiklys.

# Hvad er en Arduino

En Arduino er som en lille, smart hjerne. Den kan fortælle forskellige ting, hvad de skal gøre. I vores trafiklys skal Arduinoen fortælle de røde, gule og grønne lys, hvornår de skal lyse.

Sekventiel udførelse – trin for trin

Når vi programmerer Arduinoen, giver vi den en liste med instruktioner. Den følger denne liste, en instruktion ad gangen, ligesom når du læser en bog fra start til slut. Dette kalder vi for sekventiel udførelse.

# Prøv trafiklys

Vi har bygget vores trafiklys med nogle små, farvede lys (LED'er) og en knap. Når du trykker på knappen, sker der noget særligt: alle lys bliver røde, og trafikken stopper helt! Det er lidt ligesom når du står ved et fodgængerfelt og trykker på knappen.

# Hvordan virker det?

Når du trykker på knappen, sender den et signal til Arduinoen. Arduinoen tjekker, om der er kommet et nyt signal, og hvis der er, stopper den det normale program og gør alle lys røde. Når du trykker igen, starter programmet forfra.

# Konklusion:

At bygge og programmere et trafiklys er en sjov måde at lære om programmering på. Vi har set, hvordan en lille computer kan styre noget så stort som trafikken. Og vi har lært, hvad sekventiel udførelse betyder. Så næste gang du står ved et trafiklys, kan du tænke på alle de instruktioner, der får det til at virke.

## Visualisering
<strong>*Simple sekvensdiagram for modellen*</strong>
~~~mermaid
    sequenceDiagram
        participant User
        participant TrafficLight
        participant Arduino

        User ->> TrafficLight: Trykker på knap
        activate TrafficLight
        TrafficLight ->> Arduino : Send signal
        activate Arduino
        Arduino ->> TrafficLight : Modtag signal
        TrafficLight ->> TrafficLight : Skift til rødt lys
        TrafficLight ->> User : Alle lys er røde
        deactivate TrafficLight
        deactivate Arduino
~~~

### Forklaring af diagrammet:

*Deltagere:* Vi har tre deltagere: ```User``` (brugeren), ```TrafficLight``` (trafiklyset) og ```Arduino``` (mikrokontrolleren).

*Beskeder:* Linjerne mellem deltagerne repræsenterer beskeder, der sendes mellem dem.

*Aktivering:* ```activate``` (Trykker på knap og igang lyskrys' cyklus) og ```deactivate``` (Alle lys er røde) viser, hvornår deltagen (her trafikanterne) er aktiv i sekvensen.
### Hvordan læser man diagrammet:

1. Brugeren trykker på knappen.
2. Trafiklyset modtager signalet og sender det videre til Arduinoen.
3. Arduinoen bekræfter modtagelsen og trafiklyset skifter til rødt lys.
4. Trafiklyset informerer trafikanterne om, at alle lys er røde.

## *Udvidet sekvensdiagram / Visualiseringsmodel*. 
<strong>Ikke vist her på udstillingen</strong>
~~~mermaid
sequenceDiagram
    participant User
    participant TrafficLight
    participant Arduino
    participant TrafficSensor

    loop Normal cyklus
        TrafficLight->>TrafficLight: Grønt lys i 30 sekunder
        TrafficLight->>TrafficLight: Gul i 5 sekunder
        TrafficLight->>TrafficLight: Rødt i 30 sekunder
        alt Bruger afbryder
            User->>TrafficLight: Trykker på knap
            activate TrafficLight
            TrafficLight->>Arduino: Send signal
            activate Arduino
            Arduino->>TrafficLight: Modtag signal
            TrafficLight->>TrafficLight: Sæt alle lys røde
            TrafficLight->>User: Alle lys er røde
            deactivate TrafficLight
            deactivate Arduino
        end
        alt Sensor registrerer trafik
            TrafficSensor->>Arduino: Trafik registreret
            activate Arduino
            Arduino->>TrafficLight: Forkort grønt
            deactivate Arduino
        end
    end
~~~

***Normal cyklus:*** Vi har introduceret en normal cyklus for trafiklyset, der skifter mellem grønt, gult og rødt. Tidsangivelserne er tilføjet for at vise varigheden af hver tilstand.

***Bruger afbryder:*** Hvis brugeren trykker på knappen under den normale cyklus, afbrydes cyklussen, og alle lys sættes til rødt.

***Sensor registrerer trafik:*** Vi har tilføjet en trafiksensor, der kan sende et signal til Arduinoen, hvis der registreres trafik. Dette kan føre til, at det grønne lys bliver forkortet.