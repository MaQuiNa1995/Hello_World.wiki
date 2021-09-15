# Instalación

## Descarga
https://dl.google.com/go/go1.17.1.windows-386.msi

## Instalación en windows
Ejecuta el msi descargado

## Verificación de la instalación
go version -> go version go1.17.1 windows/386
where go -> C:\Users\MaQuiNa1995\Herramientas\Go\bin\go.exe

# Configuración del entorno

## Variables de entorno

### Windows
1. GOPATH
Es la ruta donde tendrás tu Go descargado
Valor por defecto: %USERPROFILE%\go

2. PATH
PATH -> otrasEntradas;%GOPATH%

### Linux
1. GOPATH
Es la ruta donde tendrás tu Go descargado
Valor por defecto: $HOME/go

### Verificación 
Al ejecutar el siguiente comando deberías de obtener una respuesta parecida
go version -> go version go1.17.1 windows/386

## Entorno de desarrollo

Como IDE usaremos Visual studio code en el que al entrar te dará la opción de descargar e instalar módulos que puedan sernos útiles como autocompletado y demás

[Descárgalo aquí desde la página oficial](https://az764295.vo.msecnd.net/stable/83bd43bc519d15e50c4272c6cf5c1479df196a4d/VSCodeUserSetup-x64-1.60.1.exe)

### Hola mundo en Visual studio

Crearemos un proyecto Golang y del sistema de archivos que nos creará iremos a la carpeta src y crearemos una carpeta adicional será en esta donde crearemos nuestro archivo Main.go con el siguiente contenido

`package main`

`import (`
	`"fmt"`
`)`

`func main() {`
	`fmt.Println("Hola mundo")`
`}`


Para ejecutar el programa iremos a la vista de la terminal en nuestro visual studio y como este estará ya ubicado en la carpeta de nuestro proyecto
solo tendremos que ejecutar el siguiente comando

go run .\src\carpetaCreadaPreviamente\Main.go

Adicionalmente tambien podeis a una [consola online](https://play.golang.org/) y probar allí el mismo código

Deberíamos de poder ver nuestro hola mundo

# Zonas básicas En un archivo Go
## Paquete
package main

## Import
Aqui irían todas las declaraciones de importación sobre librerías de sistema por poner un ejemplo

import (
	"fmt"
	"strconv"
)

## Función Principal

func main() {
    // Aqui iría el código de nuestro punto de entrada al proyecto
}

# Variables
En go tenemos diferentes formas de declaración de variables

## Tipos de datos básicos
https://golangbyexample.com/all-data-types-in-golang-with-examples/#Basic_Types

### Enteros

#### Signed int (Enteros)

| Tipo | Tamaño |
|-------|-------|
| int | Dependiente De Plataforma |
| int8 | 8 bits/1 byte |
| int16 | 16 bits/2 byte |
| int32 | 32 bits/4 byte |
| int64 | 64 bits/8 byte |

#### Unsigned int (Enteros)

| Tipo | Tamaño |
|-------|-------|
| uint | Dependiente De Plataforma |
| uint8 | 8 bits/1 byte |
| uint16 | 16 bits/2 byte |
| uint32 | 32 bits/4 byte |
| uint64 | 64 bits/8 byte |

### Decimales
| Tipo | Tamaño |
|-------|-------|
| float32 | 32 bits or 4 bytes |
| float64 | 64 bits or 8 bytes |

### Números complejos
| Tipo | Tamaño |
|-------|-------|
| complex64 | Parte real e imaginaria son float32 |
| complex128 | Parte real e imaginaria son float64 |

El tipo complejo por defecto es complex128

### Byte
byte es un alias para uint8 vamos que se considera un valor entero de 8 bits y representa un byte (0-255) este a su vez puede representar un caracter ASCII Golang no tiene un tipo char aluso como por ejemplo Java 

### Rune
rune es un alias para int32 por lo tanto se le considera un entero se usa para representar un **Unicode Code Point**

Unicode es un superconjunto de caracteres ASCII que asigna un número único a cada carácter que existe. Este número único se llama **Unicode Code Point**

Algunos ejemplos:
1. El dígito 0 se representa como punto Unicode U+0030 (valor decimal – 48)
1. La letra pequeña b se representa como punto Unicode U+0062 (valor decimal – 98)
1. Un símbolo de libra £ se representa como Punto Unicode U+00A3 (Valor decimal – 163)

Puedes aprender mas sobre esto en: 
[The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets](http://www.joelonsoftware.com/articles/Unicode.html)

### UTF-8
utf-8 guarda cada Unicode Code Point utilizando 1, 2, 3 o 4 bytes.

Los puntos ASCII se almacenan utilizando 1 byte. Es por eso que rune es un alias para int32 porque un Unicode Code Point puede ser de un máximo de 4 bytes en Go, ya que cada cadena está codificada usando utf-8 cada rune está destinada a referirse a un Unicode Code Point.

Por ejemplo, si imprime una cadena después de encasillarla en una matriz de runes, imprimirá el Unicode Code Point para cada uno de los caracteres.
Para la siguiente cadena "0b£" la salida será – [U+0030 U+0062 U+00A3]

### String 
En go se puede declarar una String con comillas simples y con comillas dobles

### Booleanos
Pueden tomar o true o false
Por defecto su valor es false

#### Operadores lógicos
1. AND –> &&
2. OR  –> ||
3. Negación –> !

## Inicializaciones
### Inicialización Completa
`var numero int = 1`

### Inicialización Tardía
`var numero3 int`

`numero3 = 3`

### Inicalización Abreviada (Type Inference)
`numero2 := 2`

El único problema de esta forma de declaración es que cuando, por ejemplo tenemos `numero2 := 2.` que representaría un número decimal, es que nos inicializa la variable con **float64** no hay ninguna forma de crear un **float32** por esta vía
	
### Inicialización múltiple
Podemos como en otros lenguajes usar la asignación múltiple con cualquier de las 3 formas anteriores

var nombre, github string = "MaQuiNa", "https://github.com/MaQuiNa1995"

numero, numero2 := 1, 2




