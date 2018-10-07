# ICP - 7 Implement Drag, Drop, Zoomable, Collapsible Tree with auto-sizing to a tree layout using D3js.

**Name:** Murali Krishna Sai Chukka.

**Class Id:** 05

**Partner Name:** Venkatesh Ponduri.

**Partner Class Id:** 23

## Objective :  

To Implement Drag, Drop, Zoomable, Collapsible Tree with auto-sizing to a tree layout using D3js.

## Approach : 

For zoom functionality, add zoom listener to the SVG and write zoom handler code in that listener. For Collapsible functionality, added a click method to the node on click method and handle the collapsible code in that method. For drag and drop functionality, add drag listener method to the node and handle both drag and drop code. 
## Modules : 

1. Tree layout.
       
## Source code : 

https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/tree/master/ICP_7

## Screenshots :

**1. Home Page:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/Screen-1.PNG "")

**2. Collapsible Feature:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/Screen-2.PNG "")

**3. Zoom Feature:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/Screen-3.PNG "")

**4. Drag and Drop Feature:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/Screen-4.PNG "")

## Code Explanation:

**Zoom feature:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/1.zoom-code-1.PNG "")

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/2.zoom-code-2.PNG "")

Firstly, we need to create zoomListener and add to SVG. In the zoomListener, I added a function zoom which will call on the zoom of SVG. In zoom method, I will take translate and scale and apply to the transform.

**Collapsible feature:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/3.collapsing-code-1.PNG "")

I created two method collapse and expand which will implicitly by d3. In the collapse method, I removed the children of the current node and storing them in the _childern variable. In the expand method, I removed from _children and assign them back to children. 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/4.collapsing-code-2.PNG "")

I created a click method which will call on clicking the node. In this method, I'm calling the toggleChildren method, which will toggle the children means if the node is collapsed it will expand by adding the children back to parents and if the node is expanded it will collapse by remove the children and store them in _children. 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/5.collapsing-code-3.PNG "")

After the toggleChildren method, I called the update method by passing the node. In this update method, I write the code for adjusting the node by updating its new positions. After updating the new positions, we will remove the node by calling remove().  

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/6.collapsing-code-4.PNG "")

After adjusting the node, we need to update the link. To update the link we will follow the same process for updating the node. we will update the new position of the link and remove the link.


**Drag and Drop feature:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/7.drag-code-1.PNG "")

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/7.drag-code-2.PNG "")

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_ICP/blob/master/ICP_7/documentation/7.drag-code-3.PNG "")

## Conclusion:

In this ICP, I learned about d3js, how to create tree layout and how to do Drag, Drop, Zoomable, Collapsible in the tree layout.

***

<h2 align="center">Thank you</h2>