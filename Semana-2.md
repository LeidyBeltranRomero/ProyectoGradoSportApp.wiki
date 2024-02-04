# Semana 2

## 1. Documento del alcance
### EDT en formato árbol y formato tabular. 
[Documento EDT](https://uniandes-my.sharepoint.com/:w:/r/personal/ssa_lozanolo_uniandes_edu_co/Documents/Proyecto%201/Semana%202/EDT.docx?d=wd397923225254f5a884c4ac0ebc1b6f6&csf=1&web=1&e=bLy8Zy) 
## 2. Hoja de trabajo con objetivos, restricciones y requisitos de calidad. Épicas e historias de usuario en la plataforma escogida (DevOps, Jira)
### Se definen al menos 2 objetivos
1. Posicionarse como un jugador principal en el segmento de las aplicaciones de salud y bienestar basadas en el deporte y   la buena alimentación de sus usuarios a usuarios latinoamericanos.

2. Realizar recomendaciones sobre planes deportivos y alimenticios de acuerdo a país de residencia, condiciones fisiológicas y deporte de preferencia.   

3. Ofrecer servicios complementarios a los usuarios con el apoyo de terceros. 

### Se definen al menos 2 restricciones de negocio
1. Se tiene presupuestado 8 semanas y 4 personas para diseñar la arquitectura de este sistema, incluidas pruebas de concepto y experimentos de arquitectura.
2. Se tiene presupuestado 8 semanas y 4 personas para desarrollar la primera versión de la aplicación.
3. El entorno del sistema debe contar con una aplicación web y una aplicación móvil.
5. Toda la información de un usuario debe estar protegida contra modificaciones no autorizadas (integridad) o consulta de datos personales y médicos (confidencialidad) por personas no autorizadas para ello.
6. Se debe garantizar en todo momento que no haya suplantación de SportApp o de un usuario( Spoofing).

### Se definen al menos 2 restricciones de tecnología
1. Los servicios que soportan la aplicación web y móvil deben estar desplegados en un entorno en la nube (AWS).
2. Uso de python como lenguaje de programación de los servicios backend.
3. Uso de base de datos postgres para la persistencia de datos.
4. Uso de framework Angular para el desarrollo de la aplicación web.
5. Uso de AndroiStudio para la construcción de la app móvil. Solo compatible con sistema operativo Android.
6. El sistema debe poder integrarse con otras aplicaciones de registros deportivos como strava o trainingpeaks, para el envío o lectura de información.

### Se definen al menos 2 requisitos de calidad
Atributo de Calidad​ | En qué situación es importante este atributo de calidad​
-- | --
Latencia​ | Avisos de eventos en el lugar donde se esta realizando la actividad deportiva (Seguridad, eventos naturales) se deben informar en menos de 5 segundos.
Latencia​ | Verificación de parámetros de salud durante le ejercicio debe poder enviarse cada 5 segundos.
Latencia​ | Recordatorio de ingesta de líquidos y comida según perfil de ejercicio y consumo de calorías. se deben generar en menos de 3 segundos.
Escalabilidad​ | Cuando ocurren eventos masivos, como competencias o salidas deportivas, el registro de usuarios puede darse en grandes volúmenes, se debe seguir respondiendo en el tiempo establecido, hasta con 1000 registros simultáneos
Escalabilidad​ | En caso de eventos masivos, por ejemplo travesías de ciclo montañismo, medias maratones o maratones, es necesario que se puedan monitorear y notificar alertas y cambios a los participantes en el mismo tiempo y hasta con 1000 usuarios simultáneos
Facilidad de modificación​ | En principio SportApp está orientada a ciclismo y atletismo, pero se pueden ir agregando nuevos deportes y con ello nuevos servicios, productos y socios de negocios, sin que ellos implique más de 20 horas/hombre de desarrollo.

### Se definen el backlog de arquitectura
Tablero Jira [Backlog Arquitectura](https://uniandes-ltbeltranr1.atlassian.net/jira/software/c/projects/BA/boards/4/backlog?selectedIssue=BA-1&atlOrigin=eyJpIjoiNWJkMTZjMzE0NjU2NGY5N2JlYWYwMjJiNWY0YjY5NTEiLCJwIjoiaiJ9)

# 3. Documento de estrategia de pruebas
### El documento incluye componentes a probar
### El documento incluye alcance de las pruebas (unitarias, módulo, integrales)
### El documento incluye tipos de pruebas (manuales, automáticas, rendimiento, usabilidad, seguridad, internacionalización) 
[Documento Estrategia Prueba](https://uniandes-my.sharepoint.com/:w:/r/personal/ssa_lozanolo_uniandes_edu_co/Documents/Proyecto%201/Semana%202/estrategia-pruebas.docx?d=w7793df75c5ea49a4a0e2693138142790&csf=1&web=1&e=AzwQyc)

# 4. Visión de arquitectura
[Documento Visión](https://uniandes-my.sharepoint.com/:p:/r/personal/ssa_lozanolo_uniandes_edu_co/Documents/Proyecto%201/Semana%202/Visi%C3%B3n%20de%20Arquitectura.pptx?d=wae06613aaae2447da3368bafe6e1a2d8&csf=1&web=1&e=a4sAmw)

# 5. Board del proyecto
[Tablero Grupo 12](https://github.com/users/LeidyBeltranRomero/projects/8/views/1)
# 6. Showcase
[Video](https://uniandes.voicethread.com/share/26417832/)
