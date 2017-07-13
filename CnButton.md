The CnButton component represents a wrapper of the React VR button with a the following

additional properties.

# Props

* name

This property is used to define the name of the button (e.g. **"Buy",** **"Add to cart"**).

* color

This property is used to define the color of the button (e.g. **red**, **blue**, **yellow**).

* shape

This property is used to define the shape of the button and it can be either **rectangle** or

**circle**.

The **CnButton** can have a **CnIcon** as a child element.

**CnIcon** in it terms has only a name property, which sets the icon of the button (e.g. “shopping-
cart”). We intend to use FontAwesome icons.

**CnIcon Example**:
    
    <CnButton >
        <CnIcon name=“shopping-cart” />
    <CnButton/>

**CnButton Example**:

    <CnButton
        name=“Add to Cart”
        shape=“circle”
        color=“blue”
    >
        <CnIcon name=“shopping-cart” />
    <CnButton/>