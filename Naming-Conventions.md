# Convenciones de nombres

Al igual que una buena estructura de carpetas debemos debemos tener una buena convención de nombres para que tengamos una consistencia entere todos los miembros del equipo.

Por el momento contamos con cuatro apartados donde tenemos que tomar la convención de nombres.

1. Archivos
2. Clases 
3. Selectores
4. Funciones o métodos
5. Variables

## Archivos

Debemos de seguir un patrón para nuestros archivos. El patrón recomendado es ```feature.type.ts```
Los ```types``` son los convencionales como ```service```, ```component```, ```pipe``` , ```module``` y ```directive```.
Si el nombre del ```feature``` se divide en mas de dos palabra debemos de utilizar la convención de nombres ```kebab-case``` para hacer mas legible la funcionalidad de este mismo.

**No se utilicen abreviaturas de ningún tipo**

## Clases 
Para definir nuestras **clases** utilizaremos la convención de nombres ```PascalCase```, de igual manera el nombre de nuestra **clase** deberá de tener especificado su ```type```. Un ejemplo seria la creación de un componente:
 ```ts
@Component({ ... })
export class AppComponent { }
```

## Selectores
Para nuestros selectores utilizaremos la convención de nombres ```kebab-case```, ya que es la que por defecto nos recomienda **Angular**, la cual es la mas acertada para utilizar dentro de nuestro ```html```.

## Funciones o métodos
Para la definir nuestras funciones o métodos en nuestro proyecto utilizaremos la convención de nombres ```camelCase```

## Variables
Para la definir nuestras variables en nuestro proyecto utilizaremos la convención de nombres ```camelCase```