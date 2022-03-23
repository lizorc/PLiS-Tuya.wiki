Esta sección comprende lo que debe considerarse como los elementos de codificación estándar que se requieren para garantizar un alto nivel de interoperabilidad técnica entre el código.

Las palabras clave "DEBE", "NO DEBE", "REQUERIDO", "DEBERÁ", "NO DEBERÁ", "DEBERÍA", "NO DEBERÍA", "RECOMENDADO", "PUEDE" y "OPCIONAL" en este documento son debe interpretarse como se describe en [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Información General
* Cada archivo debe tener un solo componente de React
* React Native y React deben usar la sintaxis ES6 tanto como sea posible.
* La consola se escribe durante la depuración y se elimina inmediatamente después de la depuración.

## Nomenclatura 

**Carpetas**

* Debe usar nombres de mayúsculas y minúsculas, como _HomePage_.
* Debe ser entendible a lo que se va a trabajar, como _Calculator_ a la carpeta que se harán las operaciones necesarias.

**Archivos**

* Para los archivos JS debe usar nombres de minúsculas, como _homepage.js_
* Para los archivos CSS debe usar nombres de minúsculas, como _homepage.modules.css_
* Los componentes comunes deben ir en la carpeta _Component_

**Componentes**

* Utilizar el nombre de archivo como el nombre del componente.

 ```JavaScript
 import Footer from './Footer';
 ```

## Propiedades

**Nombre**
* El atributo `class` se reemplaza por `className`
* El atributo `for` se reemplaza por `htmlFor`

**Configuración**
* Las propiedades suelen utilizar la sintaxis `{... this.props}`.
* Si el valor del atributo se establece repetidamente, este último sobrescribirá el valor anterior.

## Declaraciones
* No use `displayName` para nombrar componentes. En cambio, nombre los componentes por referencia.


```JavaScript
export default class ReservationCard extends React.Component {
}
```

## Comentarios

Los comentarios entre componentes deben incluirse de las siguientes maneras.

```JavaScript
var content = (
  <Nav>
    {/* child comment, put {} around */}
    <Person
      /* multi
         line
         comment */
      name={window.isLoggedIn ? window.name : ''} // end of line comment
    />
  </Nav>
```

## Uso de Comillas 
JS utiliza comillas simples `'valor'`

```JavaScript
<Foo style={{ left: '20px' }} />
```

## Espaciado

Siempre incluir un espacio en los self-closing tags

```JavaScript
<Foo />
```
No use llaves en JS con espacios en el medio

```JavaScript
<Foo bar={baz} />
```

## Refs 
Siempre use use ref callbacks.

```JavaScript
<Foo
  ref={(ref) => { this.myRef = ref; }}
/>
```

## Paréntesis 
Cerrar JS tags con paréntesis cuando se tenga más de una línea a retornar.

```JavaScript
render() {
  return (
    <MyComponent className="long body" foo="bar">
      <MyChild />
    </MyComponent>
  );
}
```

## Métodos
* Brindar eventos por cada `render` en el constructor.

```JavaScript
class extends React.Component {
  constructor(props) {
    super(props);

    this.onClickDiv = this.onClickDiv.bind(this);
  }

  onClickDiv() {
    // do stuff
  }

  render() {
    return <div onClick={this.onClickDiv} />
  }
}
```

* No utilice prefijo de `_ (underscore)` para los métodos internos de un componente React.

```JavaScript
class extends React.Component {
  onClickSubmit() {
    // do stuff
  }

  // other stuff
}
```
* Asegúrese de devolver un valor en sus métodos `render`
```JavaScript
render() {
  return (<div />);
}
```