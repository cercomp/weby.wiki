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

### Config YAML files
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

