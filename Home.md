This is a screenshot of the rhythm space created with this demo. 
Nine EDM drum patterns are located according to preset coordinates. In this case the coordinates are the results of a similarity experiment with subjects.
The code sets up the space creating a Delanuay triangulation for all patterns and labeling each triangle in the space. The ID of each triangle is used to identify the triangle over which the mouse is located, so the three patterns located at the vertex can be identified.
The relative position of the mouse within the triangle and the three patterns of the vertex are fed into an crossfade algorithm which retrieves a combination of the three patterns based on the position of the mouse.

Basically it is a Rhythm Space composed of known patterns which becomes a generative space as new patterns can be created in mid points between patterns. In this case the colors of the patterns represent the style they belong to.

![](http://imgh.us/Screen_Shot_2017-03-24_at_20.04.48.png)