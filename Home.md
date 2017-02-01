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

## Patrón de diseño (MVP)
En el desarrollo de esta aplicación se ha utilizado el patrón Modelo Vista Presentador, al que se le han añadido varias capas mas, como por ejemplo los interactors, que se van a encargar de ejecutar las operaciones necesarias para obtener la información relativa a la telefonía.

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

Para conseguir la IP pública real, se han utilizado los servicios web de Amazon, realizando una petición a la siguiente URL:

    http://checkip.amazonaws.com/

## TelephonyManager
[Documentación oficial.](https://developer.android.com/reference/android/telephony/TelephonyManager.html)

Esta clase nos permite acceder a la información relativa a los servicios de telefonía de un dispositivo.

Métodos utilizados:

            telephonyManager.getNetworkOperatorName();
            telephonyManager.getCellLocation();
            getSignalStrength(telephonyManager);
            telephonyManager.getNetworkCountryIso();
            telephonyManager.getNetworkOperator();
            telephonyManager.getNetworkType();
            telephonyManager.getSimOperator();
            telephonyManager.getSimOperatorName();


## ServiceState
[Documentación oficial.](https://developer.android.com/reference/android/telephony/ServiceState.html)

Esta clase nos devuelve el estado actual del teléfono:
* IN_SERVICE: Teléfono registrado en la red.
* OUT_OF_SERVICE: Señal de radio no disponible, una causa puede ser por tener el modo avión activado.
* EMERGENCY_ONLY: Sólo números de emergencia están disponibles. Este modo está disponible cuando se inicia el dispositivo sin una SIM válida.
* POWER_OFF: Radio apagada.

Para la obtención del estado, he creado un listener que extiende de PhoneStateListener y lo he implementado de la siguiente manera:

    listener = new StateListener() {
            @Override
            public void onServiceStateChanged(ServiceState serviceState) {
                switch (serviceState.getState()) {
                    case ServiceState.STATE_IN_SERVICE:
                        serviceState.setState(ServiceState.STATE_IN_SERVICE);
                        onItemRetrievedListener.onSuccess(ServiceState.STATE_IN_SERVICE);
                        break;
                    case ServiceState.STATE_OUT_OF_SERVICE:
                        serviceState.setState(ServiceState.STATE_OUT_OF_SERVICE);
                        onItemRetrievedListener.onSuccess(ServiceState.STATE_OUT_OF_SERVICE);
                        break;
                    case ServiceState.STATE_EMERGENCY_ONLY:
                        serviceState.setState(ServiceState.STATE_EMERGENCY_ONLY);
                        onItemRetrievedListener.onSuccess(ServiceState.STATE_EMERGENCY_ONLY);
                        break;
                    case ServiceState.STATE_POWER_OFF:
                        serviceState.setState(ServiceState.STATE_POWER_OFF);
                        onItemRetrievedListener.onSuccess(ServiceState.STATE_POWER_OFF);
                        break;
                    default:
                        onItemRetrievedListener.onError("Error retrieving service state");
                        break;
                }
            }
        };
        telephonyManager.listen(listener, PhoneStateListener.LISTEN_SERVICE_STATE);

## Errores y bugs

## Trabajo pendiente
Implementar:
* setRegisterOn
* setRegisterOff 

## Funcionamiento


