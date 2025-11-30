# PolyUI Documentation:

## The Basics:

PolyUI organizes UI creation with a tree structure based around line indentation:


```
window.PUI.build(kN(this, JD, 'f'), () => {
    PUI.tree("test")    
        .div("div-1")
            .h1("Welcome")
                .css("color", "yellow")
                .css("marginBottom", "20px")
        .div("div-2")
            .button("Play", "play.svg")
                .cssSheet({ background: "green", padding: "20px" })
            .button("Options", "settings.svg")
                .background("purple")
        .h2("Footer")
            .color("white")
})
```

In this example, h1 is a child of div-1, and the buttons are children of div-2.


## Starting UI creation

To start a PolyUI tree, you must first call the build function:
```
window.PUI.build(root, () => {
    //build code
})
```

-# (The PolyUI PML class is stored at window.PUI, which is where you can get the build function from)
You must pass in the root of the tree into this function (the element that the very first div is appended to).


Next, you MUST start the build code off with the PUI.tree function:
```
window.PUI.build(root, () => {
    PUI.tree("custom-menu")
})
```

-# (We switch to 'PUI.' for the inner function because it is parsed and ran within the PolyUI script)
This function creates the very first div within the root you defined, and is where all further UI code will append into. You must pass in a name for this tree, which will be given to the divs id as: "pui-tree-{name}"