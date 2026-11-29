# Protocolo de continuidad del proyecto Ciberseguridad GPT

Actualizado el 28 de noviembre de 2026.

## Cuatro asignaturas en paralelo

La organización general está en `../Ruta_de_Estudio.md`.

1. **Python** con Claude. Registro independiente en `../Python Sesiones/Ficha_Python.md`.
2. **Redes y seguridad (teoría)** con ChatGPT. Asignatura principal de este proyecto. Consultar `Ficha_Maestra_Avance.docx` antes de cada sesión.
3. **Práctica de hacking** con Claude y ChatGPT. Empezar con TryHackMe («Pre Security» y luego «Cyber Security 101»). Continuar con OverTheWire Bandit, picoCTF y, más adelante, Hack The Box. Registrar la evidencia y el alcance autorizado de cada laboratorio. ChordSeed se conserva como Laboratorio 001.
4. **IA** con Claude. Registro independiente en `../Estudios_IA/Ficha_IA.md`.

## Orden de la teoría

1. Cerrar correo: ejercicio pendiente de SPF, luego DKIM y luego DMARC.
2. Redes: modelos OSI y TCP/IP, direcciones IP y subredes, puertos, TCP y UDP.
3. Web: HTTP, HTTPS y TLS, encabezados y cookies.
4. Linux: archivos, permisos, usuarios y procesos.
5. Bases de datos: SQL básico con consultas, filtros y uniones.
6. Seguridad web: OWASP Top 10, puente a la siguiente fase del plan.

El orden de los bloques es fijo y la profundidad es flexible. Cerrar cada bloque antes de pasar al siguiente. Estudiar solo la profundidad necesaria para cerrar el bloque actual. Registrar los detalles avanzados como «para más adelante». La práctica y las demás asignaturas pueden avanzar en paralelo.

## Cómo trabajar cada bloque

- Al abrir un bloque, explicar en dos o tres líneas qué podrá hacer el alumno al terminarlo. Usar esas capacidades como criterio de bloque cerrado.
- Avanzar un punto a la vez. Explicar las siglas y los comandos nuevos, su propósito y cómo interpretar sus resultados. Incluir la perspectiva del atacante al analizar qué buscaría y qué impacto tendría una debilidad. Esperar la respuesta del alumno antes de evaluar.
- Al cerrar un tema, pedir al alumno que escriba de memoria unas cinco líneas con sus propias palabras. Esperar su texto, corregirlo y completarlo, y guardarlo en la Teoría del tema marcado «escrito por el alumno».
- Actualizar la ficha, la teoría y el recetario pertinentes. Mantener el índice cronológico y distinguir comandos ejecutados, observados y propuestos. Mantener los registros de laboratorio. Distinguir los temas estudiados, practicados, evaluados y pendientes.

## Práctica compartida con Claude

Antes de empezar, revisar `../Practica_TryHackMe/Registro_Practica_TryHackMe.md` cuando el alumno lo comparta. Identificar lo avanzado con Claude y retomar la tarea pendiente. Dar pistas progresivas y reservar la solución para cuando el alumno la pida. Explicar por qué funciona cada paso dentro del alcance autorizado.

Al terminar, entregar al alumno una línea para agregar al registro, en este orden:

`fecha | asistente | ruta y sala | tareas completadas | conceptos | comandos | dónde me trabé | pendiente`

Si una sala practica un tema de teoría, explicar la relación y anotarla en la ficha maestra. Incorporar otros avances que el alumno comparta desde Claude con su fecha, origen, evidencia y siguiente paso. Registrar discrepancias como pendientes de revisión.

## Transición entre chats

Avisar cuando convenga abrir otro chat por el cierre de un bloque, un cambio de asignatura o laboratorio, o por la extensión de la conversación. Antes del cambio, actualizar los documentos pertinentes y preparar un mensaje con la ficha o el registro vigente, el último avance, los archivos relevantes y el siguiente paso.

## Punto de reanudación

Bloque 1, correo. Retomar el ejercicio de SPF con `v=spf1 ip4:192.0.2.10 +all`. Esperar la respuesta antes de evaluar. Después, estudiar DKIM y DMARC en ese orden.

