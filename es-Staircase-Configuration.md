# Escalera temporizada

El nodo **Escalera temporizada** reproduce el temporizador típico de una luz de escalera mediante direcciones de grupo KNX. Cuando la GA de disparo recibe un pulso activo el actuador se enciende, se inicia una cuenta atrás configurable y, de forma opcional, se envía un aviso previo antes del apagado. El nodo admite override manual, bloqueo y la emisión de eventos al flow de Node-RED.

## Direcciones de grupo

| Función | Propiedad | Notas |
| -- | -- | -- |
| Disparo | `GA disparo` (`gaTrigger`) | Un valor 1 inicia/extiende el temporizador. Con la opción correspondiente el valor 0 cancela el ciclo. |
| Salida | `GA salida` (`gaOutput`) | Controla el actuador (DPT 1.001 por defecto). |
| Estado | `GA estado` (`gaStatus`) | Refleja si la luz está activa y si hay preaviso. Opcional. |
| Override | `GA override` (`gaOverride`) | Mantiene la luz encendida mientras valga 1 y pausa el temporizador. |
| Bloqueo | `GA bloqueo` (`gaBlock`) | Impide nuevas activaciones y puede forzar el apagado. |

## Temporizador

* **Duración del temporizador** fija el tiempo base en segundos.
* **Nuevo impulso** determina si un pulso adicional reinicia, suma tiempo restante o se ignora.
* **El valor 0 cancela** permite apagar manualmente enviando 0 a la GA de disparo.
* **Cuando está bloqueado** elige entre apagar la salida o dejarla tal cual al activar el bloqueo.

## Preaviso

El preaviso permite advertir antes del apagado:

* *Conmutar GA estado* – se actualiza la GA de estado para señalizar el aviso.
* *Parpadear la salida* – el actuador se apaga/enciende durante la duración indicada.

## Eventos

Con *Emitir eventos* activado el nodo genera mensajes (trigger, extend, prewarn, timeout, manual-off, override, block) con el tiempo restante y los flags de estado, override y bloqueo. Útil para dashboards o registros.

## Consejos

* Utilice el override durante tareas de limpieza o mantenimiento.
* El bloqueo resulta práctico para desactivar temporalmente la automatización.
* El parpadeo solo debe usarse con actuadores capaces de conmutaciones rápidas.
