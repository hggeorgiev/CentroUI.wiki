Field (tag) where user can enter data.

## Attributes

* #### rows, cols

Used to specify the width/height of a keyboard.

Rows for *height*, cols for *width*.

`rows={2} cols={20}` will create keyboard of **height = 2** and **width = 20**.

* #### x, y, z

Used to specify points on X/Y/Z axis.

Example: `x={2}`

* #### rotateX, rotateY

Keyboard rotation on X/Y axis.

`rotateY={30}` rotate +30 degrees (up) on X axis.

* #### textColor

Specify color of an input text.

`textColor={'black'}` specifies text color to be black.

* #### backgroundColor

Used to specify the background color of a keyboard (base color of a keyboard).

`backgroundColor={'red'}` will make background color of a keyboard red.

* #### keyboardColor

Used to specify the color of a keyboard.

`keyboardColor={'green'}` will make keyboard of color green.

* #### keyboardOnHover

Used to select elements when you mouse over them.

`keyboardOnHover={'null'}` specifies to do nothing while moused over.

## Code

    <TextInput rows={2} cols={20} 
               x={2} y={-1} z={1} 
               rotateY={null} rotateX={null} 
               textColor={'black'} backgroundColor={'white'} 
               keyboardColor={null} keyboardOnHover={null} />