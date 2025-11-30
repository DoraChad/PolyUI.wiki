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