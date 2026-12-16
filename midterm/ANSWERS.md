# Midterm Assignment – Answer Sheet

**Student name:** Flora (Weifan) Zhou
**Date:** 12/16/2026

## Introduction
I had an internship in summer 2026 at a HVAC (Heating, Ventilation and Air Conditioning) company in the United States. Engineers at this company mentioned that designing and selling HVAC systems were not just related to performances of heating or cooling devices themselves, but also a state's or a country's energy law, energy structure, energy costs, building types (some are too old), rebates, etc. This experience triggered my curiousity about urban digital twins regarding HVAC systems, since they can help estimate energy and equipment demands, which can help a sales or engineering team.

## Preparation: existing Digital Twins - related Cases

### Example 1: ResStock
Strictly speaking, ResStock is an interactive energy-modelling framework with viewing functions, rather than a digital twin of individual real buildings. However, ResStock is huge and complete, covering the whole United States.

**Link for access:** [ResStock](https://resstock.nlr.gov/)

| Question | Answer |
| --- | --- |
| What is the goal of this Project? |To gather energy and policy related information from different states together, understand hosehold and statewise energy usage, and see how changes to buildings or equipment could save energy and money.|
| What questions can it answer? |What is the percentage of different HVAC system types under each energy source? What is the energy consumption and intensity? What is the percentage of each type of energy usage in each state at a certain timeframe?|
| What is positive? |It is specifically for HVAC systems with long term statistics. Also, I can see historical data in AWS.|
| What would you have done differently? |I would make it smaller scale, but with building levels rather than having only aggregated results, since building age matters. Meanwhile I would possibly include potential upgrades.|
| Who are the target audience and stakeholders? |Local governments, energy companies, researchers, HVAC companies and urban planners. Homeowners can also look at it, but not easy to read with direct conclusion.|
| How are outcomes measured? |By comparing estimated energy use and costs before and after equippment upgrade. Actual energy bills would be needed for comparing.|

### Example 2: Helsinki Energy and Climate Atlas
This is a real digital twin, with energy prediction. There is one part that specifically interests me: Heating demand prediction based on 3D city models.

**Link for access:** [Heating demand prediction based on 3D city models](https://kartta.hel.fi/3d/heating/Apps/Helsinki/view.html)

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? |To connect Helsinki’s 3D buildings with energy information, visualize house and energy information, and predict energy demand.|
| What questions can it answer? |What's the building information including age and type? What is the heating demand? What is the heating saving potential? What is the CO2 emission|
| What is positive? |It is specific for each building,and it gives prediction of heating needs based on existing information.|
| What would you have done differently? |I would focus on Enschede. Meanwhile, since dates are missing, I would add that to my project.|
| Who are the target audience and stakeholders? |Planners, building owners, housing companies, energy companies & experts, and researchers. Residents are also stakeholders, because in case renovation happens, their homes and energy costs matter.|
| How are outcomes measured? |By comparing assumption with real energy and heating equippment usage. For energy saving, actual energy save should be checked later on.|

## 1. Decision Making

### 1.1 Your study case

**Study case:** A neighbourhood-scale digital twin for assessing building heating demand in Enschede.

Note: I plan to use Twin_Twekkelerveld as one of the sources, because I've have already worked on that during the practical exercises. The final study boundary will depend on data coverage. Note that air conditionings are not popular in Western Europe until recently, and thus I will just focus on heating.

**What is your Digital Twin goal?**
The goal is to help project viewers understand energy needs, estimat heating demand and identify buildings, and determine potential upgrades of heating infrustructures. It will gathering different information including house age, energy burden, energy source percentage, costs, etc.

**What questions can your Digital Twin answer?**
- Which buildings may have the highest estimated heating demand?
- How does estimated demand vary between different building ages, areas, and zones?
- How would equippment upgrade affect heating demand?
- Whether high-demand building areas are close to heating pipes?

**Who are your target audience and stakeholders?**

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| HVAC engineers |Experts who design and testing HVAC equippments|Determine which type of HVAC unit is the most needed and suitable in an area.|Building types, ages, energy burden, noise, room energy preserving efficiency|Medium: they know a lot about air pressure (elevation), elevation because that is related to boiling temperature of refrigerants, but they know less about each specific area| High: understand heating systems and engineering constraints |
| Sales Teams               | Those who investigate customer needs of HVAC units                                              | Predicting heating unit needs can help them determine how much advertisements they should put in a region.                                                                            | Building types, building ages, resident groups, energy costs /  taxes/ rebates                                                                            | Low-Medium: they are familiar with different regions having different needs; they use maps but do not often do quantitative analysis                                                                                                                                                                             | Medium–High: understand products, but not that familiar with urban planning or engineering                                                             |
| Building / Land Owners                          | Those who live in the house, work in the industrial area, or those who own a business place                                                                                                | Save money in a long run by purchasing new heating eqippments.                                                                                                                                                                         | Energy cost, house age (old houses may not install certain types), taxes/rebates                                                                                                                                                          | Low-Medium: they require summary or direct conclusion for pre-existing data, or simpler prediction that are straightforward.                                                                                                                                                                                                                                                                                                                  | Low-Medium: they are more price sensitive; bills are more understandable than technical questions.                                                                                                                                                       |
| City Planner/ Municipality                                                | Staff planning for the neighborhood and infrustructure upgrade on street                                                                                                                                                                                           | Identifying areas that can help energy saving to prevent energy shortage.                                                                                                                                                                                                                                       | Building cluster, house types, heating networks, energy burden / needs / price.                                                                                                                                                                                                                                          | High: they often work with spatial information.                                                                                                                                                                                                                                                                                                                                                                                                                                              | High: they work a lot with energy related topics.                                                                                                                                                                                                                                                         |

**Summary of the user requirements: what are the expected outcomes and measurements?**

Users should be able to select individual buildings (or areas), inspect its characteristics (such as age or energy cost), compare different objects selected, and see the estimated heating demand under different senarios. The expected output is a digital map with estimated annual heating demand, demand intensity, distances to heating pipes, and estimated energy saving improvements after certain upgrades. 

**How will you measure these outcomes?**

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| _Estimated annual heating demand_ | _Estimate annual heating demand for each building within the study area using a baseline year._ | _kWh/yr_ | _Pending, based on data update frequency. Weekly preffered._ |
| _Heating demand intensity_ | _Some houses reserve heat and keep warm easily, while others do not. It is more accurate to determine heating demand per unit rather than just total._ | _kWh/m²/yr_ | _Pending, based on data update frequency. Weekly preffered._ |
| _Potential heating-demand reduction_ | _Calculate the difference in energy consumption between the baseline and upgrade scenario._ | _Your answer here._ | _For each upgrade senario._ |
| _Estimated energy consumption_                                     | _Estimate electricity, fuel, etc. used before and after a heating-system upgrade, accounting for seasonal efficiency._                    | _kWh/yr, by energy source_                    | _Weekly preffered, at least montly_                    |
| _Estimated Annual Cost_                                     | _Estimated electricity or gas or propane consumption × corresponding unit price, plus relevant fixed charges. Note that energy cost can vary, and heating days can vary. _                    | Euros/yr                    | Should update montly for energy price                    |


## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| _Dataset_ | _Your answer here._ | _Your answer here._ | _Your answer here._ | _Your answer here._ | _Your answer here._ |

Add as many datasets as you need.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

_Your answer here._

### 3.2 How can you process the data?

_Your answer here._

### 3.3 Flowchart

Show the relationships and processes that need to occur in your Digital Twin. Save an image in `figures/` or write the flowchart in [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

<!-- Uncomment and update this line to show your image:
![Flowchart of the Digital Twin](figures/flowchart.png)
-->

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| _Processing or visualization step_ | _Your answer here._ | _Your answer here._ | _Your answer here._ |

## 4. Insights

### 4.1 UI mockup

Create the mockup by hand, in Figma or with a similar tool, and save an image in `figures/`.

<!-- Uncomment and update this line to show your image:
![UI mockup of the Digital Twin](figures/ui-mockup.png)
-->

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

_Your answer here._

**What are the expected outcomes?**

_Your answer here._
