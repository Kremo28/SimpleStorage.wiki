## Bienvenid@s SimpleStorage wiki!

>JAVASCRIPT

```js
const local = require("./smplestorage.module.js")

local().new("nombre", "valor"); //crear un objeto

local().new("nombre", "valor"); //crear un objeto

local().get("nombre"); //llamar un objeto

local().remove("nombre"); //borrar un objeto

local().clear("nombre"); //eliminar valores un objeto

local().change("nombre", "nuevo valor"); //cambiar el valor de un objeto


//No Module

local().new("nombre", "valor"); //crear un objeto

local().get("nombre"); //llamar un objeto

local().remove("nombre"); //borrar un objeto

local().clear("nombre"); //eliminar valores un objeto

local().change("nombre", "nuevo valor"); //cambiar el valor de un objeto
```

>HTML

```html
<script src="simplestorage.js"></script>
```

> Comprobar Valor:

```js
if(local().get("nombre") == 'juan'){

   //String con SimpleStorage

   alert("Hola" + local().get("nombre"));

}

```





