#  1. Avance de la ejecución de los experimentos de arquitectura sobre validación de ASR
### Código fuente
[Avance Repositorio Git](https://github.com/oasanchez2/SportAppExp)
### Análisis Avance
Dentro de la implementación del servicio de seguridad, el cual se estuvo trabajando se opto por conectarlo a un servicio de AWS llamado cognito que permita el manejo de usuarios y añadir características de seguridad. Pero al realizar esto encontramos algunos inconvenientes:
1. El servicio necesita por defecto al menos un servicio de notificación email o sms, en el caso del sms tiene costos adicionales por cada envió de mensaje por otro lado, el envió de email necesita habilitar un servicio adicional donde se debe contar con una configuración de dns la cual se realizo pero este no logro enviar los correos, por tanto, se activo en envió de email con cognito pero este tiene una restricción de solo 50 email al día.

2. Otro punto que se encontró al implementar este servicio es que las reglas de validación de bloqueo de usuario no son muy claras, estas son automáticas y no se encontró la forma de definir los bloqueos, ejemplo que al tercer intento fallido del login este lo bloqueé. Por tanto se esta evaluando construir almenos tres reglas que permitan desde el api generar el bloqueo manual del usuario.

Reglas para bloqueo de usuario
1. Cantidad de veces es errada la clave 3 intentos seguidos	-> Bloquear cuenta -> enviar email reset
2. Cantidad de veces es errada en un día la clave 5 intentos	-> Bloquear cuenta -> enviar email reset
3. Confirmar actualización con código de seguridad	->	-> Se envia al email -> 

#  2. Avances del prototipo versión web/móvil
[Prototipo web/movil](https://www.figma.com/file/eEimv10pEFRMT7Xztore2B/Web%2Fm%C3%B3vil?type=design&node-id=0%3A1&mode=design&t=kAHLhaBvoByH7l4U-1)
#  3. Documento de arquitectura ajustado
[Arquitectura](https://uniandes-my.sharepoint.com/:p:/g/personal/ssa_lozanolo_uniandes_edu_co/EZG4zT0Cj_RKnCyOYswaNrgBapgRqsg_8tjNmFgkKAmnlQ?email=lt.beltranr1%40uniandes.edu.co&e=SymrSf)
#  4. Plan de trabajo y tablero
[Tablero Grupo 12](https://github.com/users/LeidyBeltranRomero/projects/8)
#  5. Video con evidencias
[Video](https://uniandes.voicethread.com/share/27273998/)