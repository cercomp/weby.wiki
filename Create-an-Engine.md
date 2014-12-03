#### Creating an engine or extension

rails plugin new vendor/engines/[engine_name] --full

#### Creating init.rb in engine_name folder
```
require 'weby'
::Weby::registe_extension(Weby::Extension.new(:engine_name, author: 'Cercomp - Equipe Web', settings: [:text]))
```

#### Update informations on vendor/engines/engine_name.gemspec

#### Execute bundle install
