# Convenciones de nombres

Al igual que una buena estructura de carpetas debemos tener una buena convención de nombres para que tengamos una consistencia entere todos los miembros del equipo.

Todo el nombrado que se genere deberá ser en inglés para evitar problemas de carácteres especiales y para tener una consistencia con la convención que maneja por defecto Angular. Por el momento contamos con cuatro apartados donde tenemos que tomar la convención de nombres.

1. Archivos
2. Clases 
3. Selectores
4. Funciones o métodos
5. Variables

## Archivos

Debemos de seguir un patrón para nuestros archivos. El patrón recomendado es ```feature.type.ts```
Los ```types``` son los convencionales como ```service```, ```component```, ```pipe``` , ```module``` y ```directive```.
Si el nombre del ```feature``` se divide en más de dos palabras debemos de utilizar la convención de nombres ```kebab-case``` para hacer más legible la funcionalidad de este mismo.

**No se utilizarán abreviaturas de ningún tipo**

## Clases 
Para definir nuestras **clases** utilizaremos la convención de nombres ```PascalCase```, de igual manera el nombre de nuestra **clase** deberá de tener especificado su ```type```. Un ejemplo sería la creación de un componente:
 ```ts
@Component({ ... })
export class AppComponent { }
```

## Selectores
Para nuestros selectores utilizaremos la convención de nombres ```kebab-case```, que es la que por defecto nos recomienda **Angular**, la cual es la más acertada para utilizar dentro de nuestro ```html```.

## Funciones o métodos
Para definir nuestras funciones o métodos utilizaremos la convención de nombres ```camelCase```.

## Variables
Para definir nuestras variables utilizaremos la convención de nombres ```camelCase```.