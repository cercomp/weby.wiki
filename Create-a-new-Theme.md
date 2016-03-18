### The themes directory structure

The themes directory is `lib/weby/themes/`. Each sub-directory is a theme, where the name of the directory is the name used in the database.

```
themes/
├─ weby/
|  ├─ assets/
|  |  ├─ images/
|  |  |  └─ weby/
|  |  |     └─ thumb.png
|  |  ├─ stylesheets/
|  |  |  └─ ufg.css.scss
|  |  └─ javascripts/
|  ├─ layouts/
|  |  └─ weby.html.erb
|  ├─ locales/
|  ├─ components.yml
|  ├─ extensions.yml
|  └─ layout.yml
└─ ufg/
   ├─ assets/
   |  └─ images/
   |     └─ ufg/
   |        └─ thumb.png
   ├─ layouts/
   |  └─ ufg.html.erb
   └─ locales/
```
### Directories
#### assets
This is where the resources are placed, each under the respective directory: **stylesheets**, **javascripts** and **images**.
The file `themes/<theme-name>/assets/images/<theme-name>/thumb.png` is the one used for the theme list. The size should be 160x160 px.

#### layouts
The main html file of the theme goes here. It must be named after the theme name and use ERB template. i.e. `<theme-name>.html.erb`

#### locales
This is the home of the i18n files. Follow the example:
```
pt-BR:
  themes:
    <theme-name>:
      title:              " Theme title "
      placeholders:
        first_place:        " Topo "
        home:               " Página Inicial "
        top:                " Cabeçalho "
        bottom:             " Inferior "
```

### YAML Config files
#### extensions.yml
A list with the extensions to be installed in the following format:
```
-
  name: 'feedback'
-
  name: 'sticker'
-
  name: 'journal'
-
  name: 'calendar'

```
#### layout.yml
A list of placeholders and their sizes. Placeholders are containers in the layout, in which the user can add components into.
``` 
title: 'Título'
width: 500
placeholders:
  - names: ['first_place']
  - names: ['top']
  - names: ['left', 'home', 'right']
    height: 190
    widths: [25,50,25]
  - names: ['bottom']
```

#### components.yml
Components divided by placeholders, with their respective settings.
```
first_place:
  -
    name: 'gov_bar'
    settings: '{:background => "#7F7F7F"}'
    position: 1
    publish: true
top:
  -
    name: 'image'
    settings: '{:size=>"o", :width=>"", :height=>"", :url=>"/", :repository_id=>"", :html_class => "header", :new_tab=>"0"}'
    position: 1
    alias: "Cabeçalho(Topo)"
    publish: true
  -
    name: 'menu'
    settings: "{:menu_id => \"%{menu_id}\"}"
    position: 2
    publish: true
    menu:
      name: "Menu Superior"
left:
  -
    name: 'menu'
    settings: "{:menu_id => \"%{menu_id}\"}"
    position: 1
    publish: true
    menu:
      name: "Menu Esquerdo"
right:
  -
    settings: '{:html_class=>"portalbusca"}'
    name: components_group
    position: 2
    publish: true
    alias: Portal Busca
    children:
      -
        settings: '{:width=>"140", :align=>"right"}'
        name: search_box
        position: 1
        publish: true
bottom:
  -
    name: 'text'
    settings: "{:body => %{default_footer}, :html_class => \"footer\"}"
    position: 2
    alias: 'Rodapé'
    publish: true
home:
  -
    name: 'front_news'
    settings: '{:quant => "5"}'
    position: 1
    publish: true
```
Each component list is grouped by placeholder name. These are the components that will be inserted when the theme is applied.

### Layout
The first line of the layout file must initialize the components:
```
<% load_components %>
```
The locale must be set in the html tag
```
<html lang="<%= current_locale %>">
```
When using ruby tags, you have access to the `current_site` object. This object has attributes like title, description, etc
```
<head>
    <title><%= current_site.title %> | <%= yield :title %></title>
    <meta charset="utf-8"/>
    <meta name="description" content="<%= current_site.description %>"/>
```
This is the rest of the `<head>` section. You can add tags if you need to
```
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <!--[if lt IE 9]>
      <script src="//html5shim.googlecode.com/svn/trunk/html5.js"></script>
    <![endif]-->
    <%= csrf_meta_tag %>
    <%= favicon_link_tag favicon(current_site) %>
    <%= auto_discovery_link_tag(:rss, main_app.site_feed_url(format: 'rss'),  {:title => "#{current_site.title} - RSS"}) %>
    <%= auto_discovery_link_tag(:atom, main_app.site_feed_url(format: 'atom'),  {:title => "#{current_site.title} - ATOM"}) %>
    <%= render 'sites/shared/social_meta' %>
    <%= yield :components_stylesheets %>
    <%= stylesheet_link_tag '_webybar' %>
    <%= stylesheet_link_tag 'weby-assets' %>
    <%= yield :stylesheets %>
    <%= render 'sites/shared/loadStyles' %>
    <%= current_site.try(:head_html).try(:html_safe) %>
  </head>
```
The first line of the `<body>` tag must be the WebyBar
```
  <body>
    <%= render_webybar %>
```
Now for the rest of the body, you can render each placeholder yielding `:layout_<placeholder-name>`
```
    <div class='first_place'>
      <%= yield :layout_first_place %>
    </div>
    <div id="wrapper" <%= "style=\"max-width: #{ @main_width }px\"".html_safe if @main_width %>>
      <header>
        <%= yield :layout_top %>
        <div class="clear"> </div>
      </header>
      <section id="content">
        <div class="container"><%= yield %></div>
      </section>
    </div>
    <footer>
      <%= yield :layout_bottom %>
    </footer>
```
The `@main_width` variable is the site's width, defined in Settings.

The javascripts must be place in the end of the `<body>` section.
```
    <%= javascript_include_tag "base" %>
    <%= yield :javascripts %>
  </body>
</html>
```