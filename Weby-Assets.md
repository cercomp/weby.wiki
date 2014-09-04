Weby assets are the assets library to be used in Weby layouts. It applies style on 'labels' and 'icons' used on html code made by Weby.

Its function is centralize all style of resources that need to be stylized, regardless the layout used or the use of other style library (eg: bootstrap).

#### Labels

To apply a style on a label, is used the class "weby-label" with one of the color styles listed below:

`default` `primary` `success` `info` `warning` `danger`

![](http://f.cl.ly/items/2d2i471M2V2F44111P0G/Image%202014-05-16%20at%205.42.13%20PM.png)

Example:

``` html
<a class="weby-label default">
  text
</a>

<span class="weby-label default">
  text
</span>
```

#### Icons

To use the icons, just use the rails helper

``` erb
<%# Print the icon %>
<%= weby_icon('bomb', 'Text if it exists') %>

<%# Print the icon followed by text %>
<%= weby_icon('bomb', 'Text if it exists') %>
```