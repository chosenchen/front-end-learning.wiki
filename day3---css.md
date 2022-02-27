1. BEM (Block-Element- Modifier)     
1. Explain the three main ways to apply CSS styles to a web page    
  external part `<link>`  donn't need to write everything together.   
  style tag   `<style>`  seconde priority.   
  inline `<div style="">`   first priority, hard to debug   
   override        
1. What is CSS selector? Name some.   
  In CSS, selectors are patterns used to select the element(s) you want to style.   with property.<br>     
 `*` universal selector(everything)  classname, tagname.      
1. SASS(SCSS)/LESS   
Sass is a CSS pre-processor.It reduces repetition of CSS and saves time.   
1. CSS box model/ box-sizing
box model consist of element, padding, border.     
box-sizing property:defines how the width and height of an element are calculated: should they include padding and borders, or not. If you set box-sizing: border-box; on an element padding and border are included in the width and height.    content-box, not include.
1. CSS Flexbox   
layout
parent: display; flex-direction; flex-wrap; justify-content; align-items;    
children: order; flex-grow(ratio/proportion);flex-shrink; flex-basis(width)    
[guide to flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)     
1. CSS Grid  
It is a 2-dimensional system, meaning it can handle both columns and rows, unlike flexbox which is largely a 1-dimensional system.
```   
.container {
  grid-template-columns: 1fr 1fr 1fr;
}
```   
[guide to grid](https://css-tricks.com/snippets/css/complete-guide-grid/)

### grid with responsive square
```
.square-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(30%, 1fr));
  grid-gap: 10px;
}

.square {
  background: cadetblue;
  padding-top: 100%; /* padding trick directly on the grid item */
  box-sizing: border-box;
  position: relative;
}

.square .content { /* absolutely positioned */
  position: absolute;
  top: 0;
  right:0;
  left: 0;
  bottom: 0;
}
```
1. CSS resetting   
it is hard to remember every layout default styles. Using a CSS Reset, CSS authors can force every browser to have all its styles reset to null, thus avoiding cross-browser differences as much as possible. 
```
/* CSS Reset */
#element { 
margin:0; 
padding:0; 
font-size:100%; 
line-height:1; 
}
```
```
/* #element rules: */
#element { 
margin:5px 0 10px; 
font-size:13px; 
line-height:1.5; 
}
```
1. What is a Grid System in CSS?
1. How would you approach fixing browser-specific styling issues?   
meta tag and media query.   
1. Describe pseudo-elements and discuss what they are used for   
A CSS pseudo-element is used to style specified parts of an element.   
For example, it can be used to:   
Style the first letter, or line, of an element.  
Insert content before, or after, the content of an element.
```
p::first-letter {
  color: #ff0000;
  font-size: xx-large;
}
h1::before {
  content: url(smiley.gif);
}  //[emoji]This is a heading. 
```
1. Responsive image in HTML5  
```
img {
  width: 100%;
  height: auto;
}
img {
  max-width: 100%;
  height: auto;
}
```
1. **CSS position**     
**static(default)**: normal flow; not affected by the top, bottom, left, and right properties.     
**relative**: an element with `position: relative;` is positioned relative to its normal position. Setting the top, right, bottom, and left properties of a relatively-positioned element will cause it to be adjusted away from its normal position.  (move)  
**fixed**: an element with `position: fixed;` is positioned relative to the viewport, which means it always stays in the same place even if the page is scrolled.The top, right, bottom, and left properties are used to position the element.    
**absolute**: An element with position: absolute; is positioned relative to the nearest **positioned ancestor**.(must positioned except static).  
**sticky**: An element with `position: sticky;` is positioned based on the user's scroll position.  toggles between relative and fixed. (`position: sticky; top:0;` )     
Elements are then positioned using the top, bottom, left, and right properties. However, these properties will not work unless the position property is set first. 

1. CSS Z-index   
z-index property specifies the stack/layer order of an element. default is 0. z-index:1 layer set on the top.       
1. Display:none vs visibility: hidden    
display property to none. hides an element, the page will be displayed as if the element is not there.    
visibility:hidden; also hides an element. However, the element will still take up the same space as before. The element will be hidden, but still affect the layout.    
1. What kind of grid system did u use before
1. coding a website to be responsive vs using a mobile-first strategy
website responsive: add @media screen and (max-width: 800px)  
mobile-first strategy: add  @media screen and (min-width: 800px)
1. How could you center the items  
```
.form-container{   
    position: fixed;      
    width:100%;   
    max-width: 50rem;   
    top:50%;   
    left:50%;  
    transform: translate(-50%, -50%);   
}
```    
`margin：auto;` only for horizontally centered.    
`flexbox: dispaly: flex; justify-content: center; align-items: center;`     
`text-aligh: center `  for text.
1. form, table, input  
form: submit all the data on the form.
```
<table style="width:100%">
  <tr>
    <th>Firstname</th>
    <th>Lastname</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Jill</td>
    <td>Smith</td>
    <td>50</td>
  </tr>
  <tr>
    <td>Eve</td>
    <td>Jackson</td>
    <td>94</td>
  </tr>
</table>
```
1. `<input type="submit">` vs <`input type="button"> ` vs `<button></button>`     
will trigger submit event, button not.   
button tag could contain something inside.   
1. input name="x" and label for="x"    
combine them together and trigger the same thing.
1. em, rem   
While em is relative to the font-size of its direct or nearest parent, rem is only relative to the html (root) font-size.      