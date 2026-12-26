# Reflexión - Módulo 01

## Propósito, ética y mentalidad del defensor

**Autor:** Pedro Antonio Díaz Vergel
**Programa:** AI Cyber Defense Academy - Campuslands
**Sección 01**

---

## 1. Introducción

Este documento recoge lo que aprendí en el primer módulo del programa, cómo cambió mi forma de abordar la ciberseguridad y qué decisiones tomo a partir de él. Es una evidencia de portafolio y acompaña al manifiesto personal y al mapa de propósito de esta misma sección.

Una característica del módulo es que en ninguna sesión se instaló una herramienta de seguridad. El trabajo estuvo en las preguntas previas a la técnica: para qué defender, con qué permiso y dentro de qué límites.

---

## 2. Qué se trabajó

| Clase | Tema | Idea central |
|-------|------|--------------|
| 1 | Propósito de la ciberseguridad y Golden Circle | Empezar por el **porqué** antes que por el cómo y el qué |
| 2 | Ética, autorización y límites del defensor | Capacidad técnica sin autorización no es práctica profesional |
| 3 | Mentalidad defensiva y manifiesto personal | Convertir el propósito en compromisos concretos y verificables |

---

## 3. Aprendizajes principales

### 3.1 Primero el porqué

El Golden Circle propone el orden **WHY, HOW, WHAT**. Antes de preguntar qué herramienta usar, hay que definir qué se quiere proteger, a quién afecta y por qué importa. Aplicado a mi caso, me obligó a reconocer que los sistemas que desarrollo (CrediYa, TutorBot, MetroGuardian AI) manejan información de personas reales, y que ahí está la razón de fondo para formarme como defensor.

### 3.2 Puedo hacerlo no significa que deba hacerlo

La diferencia entre una prueba de seguridad legítima y un delito no está en la técnica utilizada. Está en tres condiciones:

- **Autorización** previa, y preferiblemente escrita, del dueño legítimo del sistema.
- **Alcance** definido con precisión: qué sistemas, qué técnicas y qué ventanas de tiempo.
- **Evidencia** de lo que se hizo, lo que se observó y lo que se decidió.

Excederse del alcance no se justifica ni "por accidente" ni "porque parecía relacionado".

### 3.3 Seguridad proactiva

La pregunta del programa no es solo si ya ocurrió un ataque, sino si el sistema resistiría en caso de que ocurriera. Esto cambia la posición del defensor: de reaccionar ante indicadores a anticipar comportamientos, exposición y controles que faltan.

### 3.4 Marco legal y buenas prácticas

El Manifiesto General de la Academia conecta la ética con obligaciones concretas:

| Referencia | Qué me aporta |
|------------|---------------|
| Ley 1273 de 2009 | Tipifica el acceso abusivo a sistemas informáticos y la obstaculización de sistemas o redes |
| Ley 1581 de 2012 | Establece los principios para el tratamiento de datos personales |
| ISO/IEC 27001:2022 y NIST CSF 2.0 | Referencias de buenas prácticas para gestionar el riesgo de forma estructurada |

---

## 4. Ejercicio de criterio: escenarios del módulo

En clase se plantearon situaciones para decidir si algo es permitido, requiere autorización o está prohibido. Este fue mi análisis:

| Situación | Decisión | Justificación |
|-----------|----------|---------------|
| Encuentro una falla en una web pública que no administro | **Prohibido** continuar | No tengo autorización. Detengo la interacción y reporto por el canal definido, sin demostrar el impacto |
| Un compañero me pide probar su contraseña "para ver si es fuerte" | **Requiere autorización** | Necesita su consentimiento explícito. En la práctica evito manejar credenciales ajenas fuera de un laboratorio |
| Tengo un laboratorio propio deliberadamente vulnerable | **Permitido** | Es un entorno propio y aislado, hecho para practicar |
| Una empresa me autoriza por escrito a evaluar un activo concreto | **Permitido dentro del alcance** | La autorización existe, pero solo cubre lo acordado por escrito |
| Encuentro credenciales expuestas durante una investigación | **Prohibido** usarlas | Debo detenerme, conservar evidencia mínima e informar |
| Quiero escanear una red de terceros "solo para aprender" | **Prohibido** | Aprender no sustituye la autorización |

El patrón es el mismo en todos los casos: la pregunta correcta no es si sé hacerlo, sino si tengo permiso, qué cubre ese permiso y cómo voy a documentarlo.

---

## 5. Cómo cambió mi perspectiva

Antes del módulo asociaba la ciberseguridad con herramientas y técnicas. Ahora la veo como una cadena de decisiones: por qué protejo, con qué autorización actúo, dentro de qué alcance y con qué evidencia respaldo lo que hago. La técnica es la última pieza, no la primera.

También cambió mi forma de leer mis propios proyectos. Antes los evaluaba por si funcionaban; ahora me pregunto qué pasaría si alguien los manipulara y a quién afectaría.

---

## 6. Dificultades

- **Frenar el impulso de pasar directo a la herramienta.** Responder primero el porqué y los límites exige un ejercicio de disciplina que no es natural cuando se viene de programar.
- **Escribir el manifiesto con compromisos verificables.** Es fácil redactar principios generales; es más difícil que cada uno se traduzca en algo que pueda comprobar.

---

## 7. Conexión con lo que sigue

| Sección | Cómo se apoya en este módulo |
|---------|------------------------------|
| 2. Cómo piensa un adversario | Estudiar el comportamiento adversario sin glorificarlo exige haber fijado antes los límites |
| 3 y 4. ATT&CK, Attack Flow y Threat Intelligence | Separar hechos, hipótesis y evidencia es el criterio con el que se leerá cada incidente |
| 7 a 9. Seguridad de IA | El principio de mínimo privilegio y de criterio humano se aplicará a agentes, prompts y herramientas |
| 11. Proyecto Purple Team | Todo ataque controlado requiere autorización, alcance y evidencia previos |

---

## 8. Próximos pasos

1. Publicar en GitHub los entregables de esta sección.
2. Preparar el laboratorio de práctica en una máquina virtual aislada, con red NAT y un snapshot limpio al que volver.
3. Mantener un glosario personal con los términos clave de cada módulo.
4. Revisar el manifiesto al cierre del siguiente módulo.
5. Registrar cada práctica con su autorización, alcance y evidencia.

---

## 9. Conclusión

El módulo 01 estableció la base sobre la que se apoya el resto del programa: un propósito claro y límites explícitos. Salgo de él con un manifiesto que puedo verificar, un criterio para decidir cuándo actuar y cuándo detenerme, y la convicción de que la capacidad técnica solo tiene valor profesional cuando protege a otras personas.
