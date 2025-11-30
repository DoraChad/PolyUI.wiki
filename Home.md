# PolyUI Documentation:

## The Basics:

PolyUI uses a tree like structure to organize UI:

```
            window.PUI.build(kN(this, JD, 'f'), () => {
                PUI.tree("test")    
                    .div
                        .h1("Welcome")
                            .css("color", "yellow")
                            .css("marginBottom", "20px")
                    .div
                        .button("Play", "play.svg")
                            .cssSheet({ background: "green", padding: "20px" })
                        .button("Options", "settings.svg")
                            .background("purple")
                    .h2("Footer")
                        .color("white")
            })
```