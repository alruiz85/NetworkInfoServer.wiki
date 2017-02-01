# NetworkInfoServer

## Introducción
NetworkInfoServer es una aplicación Android, que actúa como un servidor frente al cliente [NetworkInfoClient](https://github.com/alruiz85/NetworkInfoClient/wiki).

El propósito del servidor es recopilar los siguientes datos y enviarlos vía sockets al cliente:
* Nombre del operador.
* Localización de la celda conectada.
* Fuerza de la señal.
* Código ISO del país.
* Código de la operadora.
* Tipo de red a la que se está conectado.

## Permisos
Para funcionar, la aplicación requiere de los siguientes permisos:

    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />

Debido a la particularidad de Android 6 y superiores en relación a los permisos, se ha implementado la funcionalidad para comprobar el permiso de localización, y en caso de estar deshabilitado, pedir al usuario que lo habilite en tiempo de ejecución.

Este permiso es necesario para conseguir la localización de la celda a la que se está conectado.

    telephonyManager.getCellLocation()

## Gestión IP
Para la correcta conexión cliente-servidor, se han añadido un par de métodos que se ejecutan al iniciar la aplicación Android, que nos devuelven la IP del servidor.
Si estamos en una red local, deberemos utilizar dicha IP. En caso de estar en otra localización o desde una red móvil, debemos utilizar la IP pública.
Se ha probado la conexión en ambos escenarios satisfactoriamente.

## TelephonyManager
[Documentación oficial.](https://developer.android.com/reference/android/telephony/TelephonyManager.html)

## ServiceState
[Documentación oficial.](https://developer.android.com/reference/android/telephony/ServiceState.html)

## Errores y bugs pendientes

## Funcionamiento


