### Weby Assets

É a biblioteca de assets para ser usada nos layouts do weby. Aplica estilo nos `labels` e nos `icons` usado no html gerado pelo weby.

O objetivo dessa biblioteca é ter centralizado todo estilo para os recursos que o weby gera e necessita que esses sejam estilizados, independente do layout usado e se ele usa ou não alguma biblioteca de estilo (eg. bootstrap).

#### Labels

Para aplicar um estilo ao labels é usado a classe `weby-label` e em conjunto o estilo de cor usada que são:

`default` `primary` `success` `info` `warning` `danger`

![](http://f.cl.ly/items/2d2i471M2V2F44111P0G/Image%202014-05-16%20at%205.42.13%20PM.png)

ex
``` html
<a class="weby-label default">
  texto
</a>

<span class="weby-label default">
  texto
</span>
```

#### Ícones

Para usar os ícones basta usar o helper do rails

``` erb
<%# Imprime o ícone %>
<%= weby_icon('bomb', 'Texto se existir') %>

<%# Imprime o ícone em seguida do texto %>
<%= weby_icon('bomb', 'Texto se existir') %>
```