Welcome to the diagrams wiki!
Here's an example of a diagram that you could make:
![something went wrong with displaying the image](http://kiraprograms.com/diagramsExampleImg.png)

Change the unit size:
```javascript
size(150);
```
Now the center of the screen is the point (0.5,1) (by default it is 0,0).
```javascript
changeCenter(0.5,1); 
```
Draw the axis:
```javascript
axis();
```
Make the vertecies:
```javascript
var b = new vertex(-2,2,"blue");
var d = new vertex(sqrt(3)*2 - 1,-1);
var origin = new vertex(0,0);
```

Make a regular polygon (creates a list of points that make up the regular polygon, where the bottom edge is horisontal):
```javascript
var pent = makeRegularPolygon(5,origin,2/*distance between points*/);
var e = new vertexFromAngle(pent[3],pi()/4, 5);
```

Multipoint line (needs at leas 2 vertecies)
```javascript
var eabc = new line([e,pent[3],b,pent[1]],3,"orange");
```

Polygon (doesn't need to come from a regular polygon)
```javascript
var equalateral = new polygon([pent[0],pent[1],pent[2],pent[3],pent[4]],5,"red");
```

Circle
```javascript
var myCircle = new circle(e,1);
```

Find a vertex based on the intersection of 2 lines
```javascript
var intersect = new vertexFromIntersection(eabc,equalateral);
```

Write text in a random place:
```javascript
title("My Cool Graph!",1,3,50,"green");
```

Draw the shapes. I like to draw them before the vertices so you can see them better.
```javascript
eabc.draw();
equalateral.draw();
myCircle.draw();
```

draw and label the vertices:
```javascript
b.label("b","NW");
e.label("e","n");
pent[0].label("g","e");
pent[1].label("d");
pent[2].label("c");
pent[3].label("a","sw");
pent[4].label("h","se");
intersect.label("f");
origin.label("origin","e");
b.labelCoords("S");
e.labelCoords("w");
intersect.labelCoords("w");
```

This code will output the image on top!