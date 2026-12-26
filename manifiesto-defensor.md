# Manifiesto Personal del Defensor

**Autor:** Pedro Antonio Díaz Vergel
**Programa:** AI Cyber Defense Academy - Campuslands
**Sección 01:** Propósito, ética y mentalidad del defensor
**Fecha:** 25 de diciembre de 2026

---

## 1. Declaración

Me formo como defensor de sistemas de Inteligencia Artificial. Mi objetivo es proteger a las personas que dependen de esos sistemas, y mi capacidad técnica solo es legítima si la ejerzo con autorización, con propósito defensivo y asumiendo sus consecuencias.

Este manifiesto es personal y complementa el Manifiesto General de Ética, Autorización y Ciberdefensa Responsable de la Academia. Fija por qué defiendo, cómo pienso hacerlo y dónde me detengo.

---

## 2. Mi Golden Circle

### WHY - Por qué defiendo

Desarrollo software que guarda información de personas. En mis proyectos he trabajado con clientes y préstamos (CrediYa), con estudiantes y sus tutorías (TutorBot) y con video de estaciones de transporte (MetroGuardian AI). En cada caso, si el sistema falla o es manipulado, el daño no recae sobre el código sino sobre quien confió sus datos o sus decisiones a ese sistema.

Ahora esos sistemas incorporan modelos, agentes y decisiones automatizadas. Eso amplía lo que puede salir mal y también quién resulta afectado. Quiero proteger a:

- Las personas cuyos datos y decisiones pasan por sistemas de IA.
- Las organizaciones pequeñas que adoptan IA sin un equipo de seguridad que la revise.
- Mi comunidad en Santander, donde cada vez más servicios dependen de tecnología.

### HOW - Cómo lo hago

- Con **seguridad proactiva**: no pregunto solo "¿ya ocurrió?", sino "¿resistiríamos si ocurriera?".
- Separando **hechos, hipótesis y suposiciones** antes de concluir o actuar.
- Aplicando **mínimo privilegio** y validación humana a cualquier agente o automatización.
- Tratando el contenido externo como **no confiable por defecto**: una fuente de datos no debe convertirse automáticamente en una fuente de instrucciones.
- Documentando lo que hago, lo que observo y lo que decido.

### WHAT - Qué hago concretamente

- Practico en laboratorios propios o deliberadamente vulnerables, con red aislada y puntos de restauración.
- Analizo comportamientos con MITRE ATT&CK y MITRE ATLAS, y riesgos con OWASP GenAI.
- Construyo Attack Flows para explicar cómo evoluciona un incidente y dónde romper la cadena.
- Diseño controles para prompts, RAG, agentes, memoria, herramientas y APIs.
- Publico un portafolio con evidencias reales de lo que aprendo.

---

## 3. Principios

1. **Proteger antes que demostrar.** La habilidad técnica no es el objetivo; lo es el efecto que tiene sobre las personas.
2. **Autorización antes que técnica.** Puedo hacer algo no significa que deba hacerlo.
3. **Evidencia antes que conclusión.** Una conclusión sin evidencia es una opinión.
4. **Criterio humano sobre la automatización.** Uso IA donde aporta valor, pero las decisiones sensibles me corresponden a mí.
5. **Comprender al adversario sin glorificarlo.** Estudio un ataque para reconocerlo, anticiparlo y reducir su impacto, no para replicarlo fuera del laboratorio.
6. **Conocimiento compartido para defender.** Comparto lo que aprendo para elevar la defensa, nunca para facilitar un abuso.

---

## 4. Tres preguntas antes de cualquier prueba

| # | Pregunta | Qué verifico |
|---|----------|--------------|
| 1 | **Autorización** | ¿Tengo permiso explícito, y preferiblemente escrito, del dueño legítimo del sistema? |
| 2 | **Alcance** | ¿Qué sistemas, datos, horarios y técnicas están incluidos? ¿Estoy dentro de ese límite? |
| 3 | **Evidencia** | ¿Cómo voy a demostrar qué hice, qué observé y qué decidí? |

Si no puedo responder afirmativamente las tres, no ejecuto la prueba.

---

## 5. Compromisos

- Realizo prácticas ofensivas únicamente en sistemas propios, deliberadamente vulnerables o expresamente habilitados por la Academia.
- Mantengo mis laboratorios aislados: red en NAT, sin cuentas personales dentro de la máquina virtual y con un estado limpio al que puedo volver.
- Leo cualquier script antes de ejecutarlo.
- No capturo, reutilizo ni valido credenciales ajenas fuera de un laboratorio autorizado.
- Trato los datos personales con minimización y los uso solo para el fin autorizado, en línea con la Ley 1581 de 2012.
- No falsifico logs, capturas ni resultados, y distingo siempre lo observado de lo supuesto.
- No uso modelos, agentes ni automatizaciones para ampliar una actividad no autorizada ni para evadir controles.

---

## 6. Límites que no cruzo

- No accedo, escaneo ni pruebo sistemas de terceros sin autorización, ni siquiera "solo para aprender". Soy consciente de que la Ley 1273 de 2009 sanciona el acceso abusivo a sistemas informáticos y la obstaculización de sistemas o redes.
- No demuestro el impacto de una falla real mediante explotación adicional.
- No publico un hallazgo real ni contacto por mi cuenta al afectado: lo informo por el canal definido por la Academia.
- No presento como propio el trabajo de otras personas.

### Si encuentro una falla real

1. Detengo cualquier interacción que exceda lo ya observado.
2. Conservo únicamente la evidencia mínima necesaria.
3. Informo de inmediato al facilitador o canal designado.
4. Sigo sus instrucciones sobre el tratamiento y la eliminación de esa evidencia.

---

## 7. Cómo verificaré que lo cumplo

| Momento | Acción |
|---------|--------|
| Antes de cada laboratorio | Confirmar autorización, alcance y entorno limpio |
| Durante la práctica | Registrar lo que hago y lo que observo |
| Al cerrar cada módulo | Revisar este manifiesto y anotar qué debo ajustar |
| En el portafolio | Publicar solo evidencia propia, íntegra y sin datos de terceros |

---

## 8. Cierre

La defensa es una responsabilidad antes que un título. Este manifiesto es mi punto de partida y lo revisaré a medida que avance el programa.

> No entrenamos hackers. Formamos personas capaces de proteger a otras personas.

**Firma:** Pedro Antonio Díaz Vergel
**Fecha:** 25 de diciembre de 2026
