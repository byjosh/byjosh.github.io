# Polar M400 reliability
I recently became interested in how reliable a Polar M400 fitness watch is as a step tracker.

## The data source
I kept a diary (late October to late December 2026) and was noting movement between rooms indoors (e.g. bedroom to living room) and outdoor movements. For indoors the diary focused on movements between rooms (a standardised reference  distance for a route was measured for the relevant room change) as movements within rooms, e.g. moving a couple of meters within the living room, would have involved a ridiculous level of record keeping and accuracy. And under the circumstances movement within rooms would often be relatively small compared to movement between rooms (e.g. 20% perhaps).

The other data source of course is the Polar M400 fitness watch (ankle-worn - so typing movements for instance are not detected as steps).

The data was collected both in context of indoor movement - and a regular short (sub 200m one way) outdoor trip.
The step count was captured as photos of the M400 on the appropriate screen:
 * at the start of the outdoor trip,
 * at the midpoint destination - point of turning around to head back (unlike photos at start and end midpoint ones taken only on some days)
 * and the end (about to go back indoors).

## The statistics

Thus there is: metres (calculated from the recorded movement in diary using those standardised reference distances for the movement), steps at each journey point where recorded, the ratio of metres and steps - as metres per step, and given the indoor/outdoor distinction and the known outdoor route it was possible to calculate metres per step just for the outdoor section.

## The results
The full dataset is at the bottom of this page - including metres per step calculate just for the outdoor trip.
Before the full dataset there is the subset using data recorded at the start of the outdoor trip - which hence gives metres per step just for indoor activities - and it is this metric - compared to metres per step for outdoor trip which is of interest.

## Analysis
Looking at the metres per step just for the outdoor trip (the final column in the full dataset) it is obvious that is is quite reliable. Where there are separate figures for the outward and return leg of the outdoor trip the outward figure is a bit higher - but they are clustered strongly around 0.69m per step.

This reliability reflects two things: 1) I am following an extremely similar route outdoors each trip (so the standardised reference distance used will have a constant, and one would hope realistic ratio to the actual distance walked) and 2) the reliability of the M400 itself under these conditions - i.e. evaluated for fairly continuous walking of a distance a bit under 200m it gives reliable results.

The situation with the indoor measurements are a bit different. There could be step recording issues or movement recording issues:
 * the step recording issue could be that the shorter more discontinuous movements of walking indoors (instead of regular strides one has to stop to navigate doors, stairs, picking up objects one might want to take to another room etc.) might make it less easy for a consumer fitness watch to capture every step reliably,
 * the movement recording issue (really a diary writing issue) is that aforementioned focus on inter-room movements in the diary - not movements within a room. So if one goes to the living room, stays there and tends to the fire or tidies the room or something like that without leaving the room only the trip into, and eventually out of the living room would be recorded.

Fortunately these two issues give predictions in opposite directions and the availability of the outdoor metres per step statistic gives us a reference point to compare with and get some idea of what is happening.

If the M400 was extremely bad at recording indoor steps then both the metres per step indoors should be larger than that 0.69m per step average for outdoors - and at some points it should show inhuman stride lengths. E.g. if 0.69m is a normal stride length for me but indoors the M400 recorded only a third of the steps then the metres per step figure should show up as say 2m metres per step in some cases. As we'll see in the graphics - there are some larger stride lengths but not the inhuman ones (instead one sees empty ellipses circling where I looked but found no evidence for the latter hypothesis of extreme unreliability leading to inhuman stride lengths).

If the focus on inter-room movements is the issue then the metres recorded will stay fixed but the step count may increase - leading to low metres per step figures. E.g. this would happen if one went to the living room and then stayed there some time and moved about the living room - more steps on the step counter - but not in the diary. This prediction does show up in the graphics below - as the dots highlighted with an ellipse.

And in theory both those predictions could show up - if true - on different days. On one day one's movements could be the movements between the rooms and little else and on these days an inhuman stride length could become evident - if the M400 was very poor at reliably capturing all the steps walked indoors (but we do not see that). And yet on other days the M400 might exhibit more complete recording of the steps AND movements within rooms, not between them, might be more prominent - resulting in lower metre per step figures (we see this).

<img alt="Histogram of metres per step binned per 0.05 - 7 values between 1 and 1.2, 5 values clustered between 0.7 - the outdoor value - and 0.9, and a strong contingent, 14 values between 0.35 and 0.65" src="/assets/img/uploads/histogram_metres_per_step.png">

What happens: based on the full dataset and the histogram for the starting point data only the M400 is moderately less reliable indoors - seen as days when the metres per step figure is around 1m and on occasions is up to 1.2m. But for someone my height a metre is a very large stride but not ridiculous as taking a big step forward - but taken together with the figures approaching 1.2m a step are clearly a sign the M400 can fail to detect some steps indoors.

### Steps per metre recorded (for mostly indoor activity)

<figure><img alt="" src="/assets/img/uploads/steps_per_metre.png"><figcaption>Steps per metre. Note the ellipse filled with dots representing metres recorded clustered around 100 yet varying amounts of steps - most likely explanation (given consistency outdoors) is the movements recorded do not fully capture the movement that M400 is counting steps for. Also note empty ellipse one would expect to have filled with a dot or two if it was possible to walk three or four hundred metres but only have the M400 record say a half or a third of the steps.</figcaption></figure>


### Metres per step (for mostly indoor activity) - the ratio one would use to convert steps counted into metres walked
<figure><img alt="" src="/assets/img/uploads/metres_per_step.png"><figcaption>Metres per step. Note the ellipse circling metres recorded clustered around 100 yet varying amounts of steps - most likely explanation (given consistency outdoors) is the movements recorded in diary do not fully capture the movement that M400 is counting steps for. Again note the empty ellipse that would likely have a few dots in or near it if the recorded movement was high yet somehow the M400 was really bad at capturing the movement indoors with any consistency.</figcaption></figure>


The empty ellipses in these figures signal areas where we might expect a dot (not many but one or two) where the movements in diary record several hundred metres of movement yet very few steps get recorded - giving very high metres per step statistics. This does not happen to a ridiculous degree (the ellipses are empty) - instead it happens to a moderate degree - those histogram values with at or above 1m per step.

However what is a lot more evident is the prediction about the focus on room movements. There are multiple days when the movements recorded at point of starting outdoor trip were around 100m - however that translated to between 100 and nearly 300 steps recorded depending on the day. While I will reduce my stride length when very ill the likely explanation is movements within rooms not recorded boosting the step count on the M400 while, as within a room, not getting recorded in the diary. When the indoor movements give 0.35m per step yet the outdoor trip is 0.71m a step the likely explanation is a bit of unrecorded movement within a room (rather than me shuffling about inside).

## The outcome
So if the M400 was being used almost exclusively indoors then 1m or at the very most 1.1m might be an appropriate upper limit on the multiplier for me to use to get metres moved from steps counted by M400.

But the outdoor trips have a median of 534 steps and are quite reliable at clustering about 0.7m per step. So if used almost exclusively outdoors then 0.7m (in my case) would clearly be the multiplier to use for outdoor distances.

And if one really cared and was very nerdy after doing a similar exercise for oneself (to get a reliable outdoor metres per step average and an upper limit on the indoor metres per step figure) one could record step counts when going indoors to outdoors and vice versa and then apply different multipliers for different segments. Between people height obviously is likely to affect stride length but even for the same person whether they are feeling energetic or feeling very ill, whether they are unladen or carrying a load or even the clothing they are wearing (athletic gear vs. extremely formal clothing) might change things. So of course these multipliers are context dependent rather than a figure that has an inherent value for each person and which will remain immutable & unaffected by circumstances.

Using an example of a 7 metre distance that would be 10 steps outdoors (for me with a reliable 0.7m per step figure under those conditions) one can see it would be 7 steps to give a 1 metre per step figure for indoors. So there is reason to think the M400 does fail to capture a notable number of steps indoors. But I think considered all round the performance is still useful and clearly quite reliable (given the outdoor performance and the indoor performance not ever giving any really inhuman stride lengths like 2m or more) - and this exercise gives a decent evidence base for allowing a 1m per step multiplier if indoor use is utterly dominant (and conversely 0.7m would be correct if outdoor use dominated).

## The datasets
There are two datasets - the first is a subset of the full dataset - used for the scatter plots and histogram - and is just the data measured at the beginning of the outdoor trip - therefore all the metres recorded and step counts are based on lots of discrete, mostly indoor movements (e.g. go from bedroom to living room).  These movements 

| Date | position relative to outdoor trip (start indicates activity is recorded up to starting point of outdoor trip) | recorded metres | steps recorded on M400 | metres per step - day so far |
| --- | --- | --- | --- | --- |
|28/10/26|start|108.4|100|1.084|
|29/10/26|start|162.2|158|1.02658227848101
30/10/26|start|91|90|1.01111111111111
09/11/26|start|128.14|228|0.562017543859649
10/11/26|start|431.2|798|0.540350877192983
08/12/26|start|166.62|142|1.17338028169014
09/12/26|start|91.2|142|0.642253521126761
11/12/26|start|200.4|564|0.35531914893617
19/12/26|start|100.8|184|0.547826086956522
22/12/26|start|914|1193|0.766135792120704
16/12/26|start|122.6|264|0.464393939393939
19/11/26|start|447.8|1222|0.366448445171849
20/11/26|start|104.6|296|0.353378378378378
21/11/26|start|475.2|470|1.01106382978723
23/11/26|start|233|386|0.603626943005181
24/11/26|start|160.4|212|0.756603773584906
25/11/26|start|51.4|104|0.494230769230769
26/11/26|start|391|554|0.705776173285199
27/11/26|start|333.2|382|0.872251308900524
01/12/26|start|64.2|54|1.18888888888889
02/12/26|start|103.4|122|0.847540983606557
04/12/26|start|106.8|226|0.472566371681416
24/12/26|start|107.4|90|1.19333333333333


The full dataset is as follows

| Date | "position (start is backdoor, midpoint is midpoint of outdoor trip,  end is back at starting point of outdoor trip – same route out and back)" | recorded metres | recorded steps | metres per step – day so far | metres per step for outdoor trip – if two values per date one is outward leg and other is return leg
| --- | --- | --- | --- | --- | --- |
28/10/26 | start | 108.4 | 100 | 1.084 |
28/10/26 | end | 480 | 607 | 0.790774299835255 | 0.732938856015779
29/10/26 | start | 162.2 | 158 | 1.02658227848101 |
29/10/26 | midpoint | 348 | 422 | 0.824644549763033 | 0.703787878787879
29/10/26 | end | 533.8 | 686 | 0.778134110787172 | 0.703787878787879
30/10/26 | start | 91 | 90 | 1.01111111111111 |
30/10/26 | midpoint | 276.8 | 340 | 0.814117647058824 | 0.7432
30/10/26 | end | 462.6 | 624 | 0.741346153846154 | 0.654225352112676
09/11/26 | start | 128.14 | 228 | 0.562017543859649 |
09/11/26 | midpoint | 313.94 | 481 | 0.652681912681913 | 0.734387351778656
09/11/26 | end | 499.74 | 769 | 0.649856957087126 | 0.645138888888889
10/11/26 | start | 431.2 | 798 | 0.540350877192983 |
10/11/26 | end | 802.8 | 1384 | 0.580057803468208 | 0.634129692832764
08/12/26 | start | 166.62 | 142 | 1.17338028169014 |
08/12/26 | midpoint | 352.42 | 396 | 0.889949494949495 | 0.731496062992126
08/12/26 | end | 537.8 | 686 | 0.783965014577259 | 0.639241379310345
09/12/26 | start | 91.2 | 142 | 0.642253521126761 |
09/12/26 | midpoint | 277 | 406 | 0.682266009852217 | 0.703787878787879
09/12/26 | end | 462.8 | 678 | 0.68259587020649 | 0.683088235294118
11/12/26 | start | 200.4 | 564 | 0.35531914893617 |
11/12/26 | midpoint | 386.2 | 806 | 0.479156327543424 | 0.767768595041322
11/12/26 | end | 572 | 1077 | 0.531104921077066 | 0.685608856088561
19/12/26 | start | 100.8 | 184 | 0.547826086956522 |
19/12/26 | midpoint | 286.6 | 430 | 0.666511627906977 | 0.755284552845529
19/12/26 | end | 472.4 | 706 | 0.669121813031162 | 0.673188405797101
22/12/26 | start | 914 | 1193 | 0.766135792120704 |
22/12/26 | midpoint | 1099.8 | 1457 | 0.754838709677419 | 0.703787878787879
22/12/26 | end | 1286.1 | 1743 | 0.737865748709122 | 0.651398601398601
16/12/26 | start | 122.6 | 264 | 0.464393939393939 |
16/12/26 | end | 494.2 | 799 | 0.618523153942428 | 0.694579439252337
19/11/26 | start | 447.8 | 1222 | 0.366448445171849 |
19/11/26 | midpoint | 633.6 | 1468 | 0.431607629427793 | 0.755284552845529
19/11/26 | end | 819.4 | 1736 | 0.472004608294931 | 0.693283582089552
20/11/26 | start | 104.6 | 296 | 0.353378378378378 |
20/11/26 | midpoint | 290.4 | 556 | 0.522302158273381 | 0.714615384615385
20/11/26 | end | 476.2 | 838 | 0.568257756563246 | 0.65886524822695
21/11/26 | start | 475.2 | 470 | 1.01106382978723 |
21/11/26 | midpoint | 661 | 730 | 0.905479452054795 | 0.714615384615385
21/11/26 | end | 846.8 | 1000 | 0.8468 | 0.688148148148148
23/11/26 | start | 233 | 386 | 0.603626943005181 |
23/11/26 | end | 586.2 | 930 | 0.630322580645161 | 0.649264705882353
24/11/26 | start | 160.4 | 212 | 0.756603773584906 |
24/11/26 | end | 532 | 745 | 0.714093959731544 | 0.69718574108818
25/11/26 | start | 51.4 | 104 | 0.494230769230769 |
26/11/26 | start | 391 | 554 | 0.705776173285199 |
26/11/26 | end | 762.6 | 1078 | 0.707421150278293 | 0.709160305343512
27/11/26 | start | 333.2 | 382 | 0.872251308900524 |
27/11/26 | end | 704.8 | 881 | 0.8 | 0.744689378757515
01/12/26 | start | 64.2 | 54 | 1.18888888888889 |
01/12/26 | end | 435.8 | 630 | 0.691746031746032 | 0.645138888888889
02/12/26 | start | 103.4 | 122 | 0.847540983606557 |
02/12/26 | end | 475 | 654 | 0.726299694189603 | 0.698496240601504
04/12/26 | start | 106.8 | 226 | 0.472566371681416 |
04/12/26 | end | 478.4 | 858 | 0.557575757575758 | 0.587974683544304
24/12/26 | start | 107.4 | 90 | 1.19333333333333 |
24/12/26 | end | 479 | 698 | 0.686246418338109 | 0.611184210526316
28/10/26 | start | 108.4 | 100 | 1.084 |
28/10/26 | end | 480 | 607 | 0.790774299835255 | 0.732938856015779
29/10/26 | start | 162.2 | 158 | 1.02658227848101 |
29/10/26 | midpoint | 348 | 422 | 0.824644549763033 | 0.703787878787879
29/10/26 | end | 533.8 | 686 | 0.778134110787172 | 0.703787878787879
30/10/26 | start | 91 | 90 | 1.01111111111111 |
30/10/26 | midpoint | 276.8 | 340 | 0.814117647058824 | 0.7432
30/10/26 | end | 462.6 | 624 | 0.741346153846154 | 0.654225352112676
09/11/26 | start | 128.14 | 228 | 0.562017543859649 |
09/11/26 | midpoint | 313.94 | 481 | 0.652681912681913 | 0.734387351778656
09/11/26 | end | 499.74 | 769 | 0.649856957087126 | 0.645138888888889
10/11/26 | start | 431.2 | 798 | 0.540350877192983 |
10/11/26 | end | 802.8 | 1384 | 0.580057803468208 | 0.634129692832764
08/12/26 | start | 166.62 | 142 | 1.17338028169014 |
08/12/26 | midpoint | 352.42 | 396 | 0.889949494949495 | 0.731496062992126
08/12/26 | end | 537.8 | 686 | 0.783965014577259 | 0.639241379310345
09/12/26 | start | 91.2 | 142 | 0.642253521126761 |
09/12/26 | midpoint | 277 | 406 | 0.682266009852217 | 0.703787878787879
09/12/26 | end | 462.8 | 678 | 0.68259587020649 | 0.683088235294118
11/12/26 | start | 200.4 | 564 | 0.35531914893617 |
11/12/26 | midpoint | 386.2 | 806 | 0.479156327543424 | 0.767768595041322
11/12/26 | end | 572 | 1077 | 0.531104921077066 | 0.685608856088561
19/12/26 | start | 100.8 | 184 | 0.547826086956522 |
19/12/26 | midpoint | 286.6 | 430 | 0.666511627906977 | 0.755284552845529
19/12/26 | end | 472.4 | 706 | 0.669121813031162 | 0.673188405797101
22/12/26 | start | 914 | 1193 | 0.766135792120704 |
22/12/26 | midpoint | 1099.8 | 1457 | 0.754838709677419 | 0.703787878787879
22/12/26 | end | 1286.1 | 1743 | 0.737865748709122 | 0.651398601398601
16/12/26 | start | 122.6 | 264 | 0.464393939393939 |
16/12/26 | end | 494.2 | 799 | 0.618523153942428 | 0.694579439252337
19/11/26 | start | 447.8 | 1222 | 0.366448445171849 |
19/11/26 | midpoint | 633.6 | 1468 | 0.431607629427793 | 0.755284552845529
19/11/26 | end | 819.4 | 1736 | 0.472004608294931 | 0.693283582089552
20/11/26 | start | 104.6 | 296 | 0.353378378378378 |
20/11/26 | midpoint | 290.4 | 556 | 0.522302158273381 | 0.714615384615385
20/11/26 | end | 476.2 | 838 | 0.568257756563246 | 0.65886524822695
21/11/26 | start | 475.2 | 470 | 1.01106382978723 |
21/11/26 | midpoint | 661 | 730 | 0.905479452054795 | 0.714615384615385
21/11/26 | end | 846.8 | 1000 | 0.8468 | 0.688148148148148
23/11/26 | start | 233 | 386 | 0.603626943005181 |
23/11/26 | end | 586.2 | 930 | 0.630322580645161 | 0.649264705882353
24/11/26 | start | 160.4 | 212 | 0.756603773584906 |
24/11/26 | end | 532 | 745 | 0.714093959731544 | 0.69718574108818
25/11/26 | start | 51.4 | 104 | 0.494230769230769 |
26/11/26 | start | 391 | 554 | 0.705776173285199 |
26/11/26 | end | 762.6 | 1078 | 0.707421150278293 | 0.709160305343512
27/11/26 | start | 333.2 | 382 | 0.872251308900524 |
27/11/26 | end | 704.8 | 881 | 0.8 | 0.744689378757515
01/12/26 | start | 64.2 | 54 | 1.18888888888889 |
01/12/26 | end | 435.8 | 630 | 0.691746031746032 | 0.645138888888889
02/12/26 | start | 103.4 | 122 | 0.847540983606557 |
02/12/26 | end | 475 | 654 | 0.726299694189603 | 0.698496240601504
04/12/26 | start | 106.8 | 226 | 0.472566371681416 |
04/12/26 | end | 478.4 | 858 | 0.557575757575758 | 0.587974683544304
24/12/26 | start | 107.4 | 90 | 1.19333333333333 |
24/12/26 | end | 479 | 698 | 0.686246418338109 | 0.611184210526316
