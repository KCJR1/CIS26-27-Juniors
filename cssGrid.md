# CSS Grid layout
grid layout- Css layout mode that divides a webpage into a rectangle grid in which to position pages element unlike flex, this is a two dimension layout

Gridcontainer - any element that has the CSS property display set to grid to create a block level grid container or inline grid
ex <div style="display:grid;"></div>

grid item - a child element of a grid container that is by default placed into a simple grid cell

grid-template-column - this is the property that defines the grid  container's number of columns and optionlly the width of columns
ex grid-template-columns: 50px 90px auto auto;
4 grid 1st 50px 2 90px 3 and 4 will split evenly across the left over space 

# controlling the grid container
gap - this property defines the gap between each grid row and column
gap: 5px 25px;


grid-template-rows - this property defines the height of each row
grid-template-rows: 20px 40px; 1st row is 20px high 2nd row is 40px high


justify-content - the property horizontally aligns the grid items inside the grid container useing values: start, end, center, stretch, space-around, space-between, space-evenly

align-content - this property vertically aligns the grid items inside the grid container useing values: start, end, center, stretch, space-around, space-between, space-evenly

# controlling grid item placement
grid-row - this property lists the grid items starting and ending row line numbers
grid-row: 1/3;

grid-column - This property lists the grid item's starting and ending colomn line numbers
grid-column 1/4;

grid-area - this property lists the item's starting and ending row and column numbers. 
grid-area: 2/3/4;

# Naming grid items (Sections)
grid-area - this concept names sections of the grid and allows you to assign elements to certain sections

grid-template-areas - this property specifies the grid layout useing the named grid items
