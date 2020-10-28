At the start of Week 2 of the course we had brainstorming sessions with our support group. We talked about ideas we already had about the datasets we got from RDW. After the brainstorm i brainstormed a bit for myself to get some more ideas.

## Mindmap
We wrote down the different datasets that were available in our mindmap and split them up in the different variables that were available in that dataset. This gave us a better overview of what was available and what could be a combination to compare.

![mindmap](https://github.com/ninoschelcher/functional-programming/blob/main/media/mindmap.png)

## Research Question
After brainstorming and looking at all the datasets i thought that electric cars was an interesting topic, it's upcoming + a relevent topic since electric cars are 'better' for the environment. So i came up with the following research question:

- How do charging point opportunities differ from within the Randstad and outside?

I thought this could be an interesting question, a lot of people live outside the Randstad and to travel to their office within The Randstad they have to use a car (could be electric) are there any big differences between the charging opportunities within and outside of The Randstad

***

## Other Research Questions
To get a better feeling about what kind of questions i could answer, i wrote them down together with the datasets i could use to find answers to them. 
- How much charging points are available in parking garages? — **Specificaties Parkeergebieden — ChargingPointCapacity**
- Where is the biggest growth in parking garages with charging points? — **Gebied & Specificaties — StartDateArea & ChargingPointCapacity**
- A lot of people are changing from 'normal' cars to electric cars, are there even enough charging points for all these cars? **Geregistreerde Auto's & Specificaties — Geregistreerde auto's & ChargingPointCapacity**
- Amount of charging points capacity per city/province in The Netherlands — **Specificaties & Geolocatie — ChargingPointCapacity & Location**
- Where is the most difficult place to charge your car in a parking garage in the Netherlands — **Specificaties & Geolocatie — Location, ChargingPointCapacity**
- Where is the easiest place to charge your car in a parking garage in the Netherlands — **Specificaties & Geolocatie — Location, ChargingPointCapacity**
- Does parking garage capacity have impact on how many charging points there are available in a parking garage? — **Specificaties —— ChargingPointCapacity & Capacity**
- Where is the 'cheapest' place to charge your car in a parking garage in the Netherlands?— **Specificaties, Geolocatie & Tariefdeel — ChargingPointCapacity, FareCalculationDesc, AreaManagerId, Location**
- Why aren't there more charging points at parking spaces? Is it because of the area where the garage is? Is it because of capacity? Maybe because of the payment method you have to use or the usage of the garage, payed or permit? Too expensive?

### Uncertainties about charging points

- If you have an electric car, do you pay the same fee as everyone for the space you take or do you pay for charging the car?
- I don't really have data about charging points that are available on the street, only in parking garages. 

### Questions that could maybe be answered with an external dataset?

- How much space is there for charging points on the street? — **Externe Dataset?** 
- Since when did the rise of charging points start? — **Externe Data(set)?**
- What have charging stations had to make room for? — **Info?**
- Are neighbourhoods with private charging points more expensive than other places? — **Externe Dataset?**
- How long do people charge their car for on average? — **Externe Dataset?**

### Potential External Datasets?
- [Parking Rates, Parking Garages and Parking Machines in Amsterdam](https://data.amsterdam.nl/datasets/vhPVaBEEW6vbCA/parkeertariefgebieden-parkeergarages-en-parkeerautomaten/) — 
- [Static Information Charging Points in Amsterdam](https://emobilitygetstatchargingpointvipprdnl.azurewebsites.net/GetStatChargingStationProxy.svc?wsdl) —