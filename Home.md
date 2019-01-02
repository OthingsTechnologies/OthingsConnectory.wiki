# Documentación

El conector Othings puede imprimir por medio de bluetooth o por red

Implementacion

Agrega el repositorio de jitpack
`allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
        google()
        jcenter()
    }
}` 

agrega la librería
`implementation 'com.github.OthingsTechnologies:OthingsConnectory:1.0.4'`


Los objetos principales son 2

## El objeto **BluetoothDevice** sirve para imprimir por bluetooth 
` OthingsConnector.BluetoothDevice`
## El objecto **NetworkDevice** sirve para imprimir por red
`OthingsConnector.NetworkDevice`

### Ejemplo de impresión por red

![](https://lh5.googleusercontent.com/VWRYzRZ3VxpcM7KTJprzaBa9Na69K6O6NMlIDadTmS1Fakfr1J5SIH0oryDFlBHi_CfVMhEmz_WpFlQcokQt=w1920-h969-rw)


### Busqueda de dispositivos por bluetooth
para poder hacer una búsqueda de dispositivos bluetooth es necesario tener el permiso **ACCESS_COARSE_LOCATION** 
### NOTA : DE NO TENER EL PERMISO, LA BÚSQUEDA DE DISPOSITIVOS BLUETOOTH SERIA NULA. 

### Ejemplo de búsqueda de dispositivo bluetooth especifico

![](https://lh4.googleusercontent.com/nl8OQT2vYMmWgbs4DXqOExAcvmIsHC96BeGNGUaGnjNbb4iNDkRePHrSj2vJ0Rahc9WhBO_t0-L82AMHQTAx=w1920-h969-rw)

### Ejemplo de búsqueda de todos los dispositivos bluetooth

![](https://lh6.googleusercontent.com/SZgIwn4xuxEnkGyOcbhLBP5xPDXgKLZZOTd9GZ6rtoG02kqi8Kgq86ZSoYaHt1bgj1SVhfqpEtBLVOco62cm=w1920-h969-rw)

### Ejemplo de búsqueda de dispositivos bluetooth con filtro de solo impresoras 

![](https://lh5.googleusercontent.com/Po7cznmZmYUetdUTUcLL2TpU9Rw4RnYUBMTg30COHtK1_5RoQGcdFRcsUvezSuQFYL5wzr9ggZUfqhOb75CH=w1920-h969-rw)

Filtros Disponibles
PRINTERS = ( SOLO IMPRESORAS )
ALL = ( TODOS LOS DISPOSITIVOS )

### Ejemplo de impresión bluetooth

![](https://lh3.googleusercontent.com/08KaMd_7vep99sA0HnSySX1tZ-OsczNaH_2wE7jYu2YJLFUJdUzGQjmi2abjX3OS2kjq6EnZ809JNM9Bo2QG=w1920-h969-rw)

