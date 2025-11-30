# PolyUI Documentation:

## The Basics:

The PolyUI organizes UI creation with a tree structure based around line indentation:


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

The API determines what elements are children of other based off line indentation.


## UI creation

To start a PolyUI tree, you must first call the build function and define a tree:
```
window.PUI.build(root, () => {
    PUI.tree(name)
})
```

Arguments:
- root: The place the tree starts from.
- name: The name of the tree (organization👍)


These functions:
- Define the root of the tree where every element is appended to
- Create a base div for organization (with and id of "pui-tree-{name}")


From here, you can define the tree however you want with these elements and these modifiers:

### All Elements:
