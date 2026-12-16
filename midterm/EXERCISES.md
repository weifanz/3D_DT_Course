# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** Flora (Weifan) Zhou
**Date:** 12/16/2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [ ] **Track A – no programming:** the 5 initial exercises
- [X] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result1](figures/track-b/practical8.png)
![Exercise B1 result2](figures/track-b/practical0801.png)
I got a map that consists of buildings, boundary (blue), open street maps, bus stops (with 400m buffer marked in red), and canopy (green mask).Information from buildings include gas useage, construction years, tree canopy, etc. 3D information regarding buildings' height was also plotted.

**Reflection**

- **What did you do?**
  I copied the python scripts provided in the tutorial, run one by one along with QGIS, used layers output from the scripts in QGIS. CBS boundaries, BAG buildings and units, elevation data are used. You can see scripts inside scripts folder, and output in data/processed/twin_twekkelerveld.gpkg.

- **What did you struggle with, and how did you solve it?**
  Initially I had difficulty with setting up environment, and I found I did not have complete library and packages installed. I asked ChatGPT about it, and I found practical 9 teaches setting up environment as well. Also, the scripts are challenging to understand, so I asked AI tools to "explain me those code in language that even children can understand".

- **How useful is it for your own digital twin? Will you use it in your final?**
  This practical is very useul, and this is a nice example of working back and forth and see the connection between QGIS software and Python scripts. I am going to use similar scripts for the final project, as analyzing and exporting layers by scripts are more convenient than by hand in software.

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/practical9.png)
I used the API key to grab and show the updated temperature in Enschede from sensors. It will show obesrvation time, temperature, map, and also a nice template. It used FastAPI, and refresh every 60s.

**Reflection**

- **What did you do?**
  I copied the code from practical 9. The first step was to run backend and test if it works, and check the difference between static page and FastAPI which can refresh without shut down and turn on the server repeatedly. The second step was to explore the sensor data, grab the link, and test if that works for backend. After completing that, I put extra css style script, as tutorial, to make the webpage look better.

- **What did you struggle with, and how did you solve it?**
  Understand the difference between static page and FastAPI is challenging, so I grabbed out my college material about Flask (which was similar, but I did not understand) plus asking ChatGPT about how information was sent and received. Also, when I copied and pasted CSS file it does not show page style, but later on I found that I set up the directory wrong, and after moving files around it was solved.

- **How useful is it for your own digital twin? Will you use it in your final?**
  This practical is very useful because FastAPI helps grabbing the latest data and refreshing in the webmap. I am not sure if I am going to use the webmap, but definitely I am going to use APIs from the website.
