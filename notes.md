# Notes
Added Flex to change how the child elements are laid out.

```css
.content{
    flex:3;
}
.sidebar{
    flex:1
}
```
This breaks the flex to be one part sidebar and 3 to main.

Justify-content defines how you want the arrangement between the child elements.

You'll see the best results for align and justify when the flex:&lt;number&gt; is not used.

People try to write the CSS in the same order as the Page, so header nav and header are above main.
Also, less specific to more, so header, then header nav.

`grid-area: header` gives the css element the name 'header'
This is then called in grid-template-areas.

Showing nested Grids.