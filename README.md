# Sistema Basado en Conocimiento Manejo Y Cuidado De Equinos

## 📘 Descripción General
Este proyecto corresponde a un trabajo académico desarrollado en formato **notebook (`.ipynb`)** para la asignatura de **Fundamentos de Inteligencia Artificial**. El objetivo es construir un **Sistema Basado en Conocimiento (SBC)** capaz de representar información del dominio equino y razonar sobre ella mediante reglas proposicionales.

El sistema modela situaciones relacionadas con:
- salud del animal,
- alimentación y estado corporal,
- vacunación,
- reproducción,
- y recomendaciones de manejo en finca.

A partir de estos elementos, el motor de inferencia puede deducir conclusiones útiles para apoyar la toma de decisiones del administrador o propietario.

---

## 🎯 Objetivos del Proyecto
- Representar conocimiento experto mediante proposiciones atómicas y reglas lógicas.
- Construir una base de conocimiento organizada para el dominio de équidos.
- Implementar un motor de inferencia proposicional.
- Aplicar inferencia hacia adelante (**Forward Chaining**).
- Aplicar inferencia hacia atrás (**Backward Chaining**).
- Mantener trazabilidad de los hechos, reglas y conclusiones generadas por el sistema.
- Explicar de forma clara cómo se obtiene cada resultado.

---

## 🧠 Fundamento Teórico

### Sistemas Basados en Conocimiento
Un Sistema Basado en Conocimiento permite almacenar información de un dominio específico en forma de hechos y reglas, de manera que un motor lógico pueda razonar sobre ellos y producir conclusiones coherentes.

En este proyecto, el conocimiento se expresa mediante:
- **proposiciones atómicas**, que representan hechos simples del dominio;
- **reglas de inferencia**, que conectan condiciones con conclusiones;
- **valores lógicos**, que permiten registrar si un hecho es verdadero, falso o desconocido.

---

### Lógica Proposicional y Cláusulas de Horn
La lógica proposicional es adecuada cuando el conocimiento puede expresarse como afirmaciones concretas del tipo “si ocurre esto, entonces se concluye aquello”.

Las reglas utilizadas siguen una estructura similar a las **cláusulas de Horn**, porque:
- tienen una conjunción de antecedentes,
- producen una única conclusión,
- y facilitan la implementación eficiente de motores de inferencia.

---

### Inferencia hacia Adelante
El enfoque **Forward Chaining** parte de los hechos disponibles y aplica reglas cuya parte condicional ya se cumple. De esta forma, el sistema va derivando nuevas conclusiones hasta no poder avanzar más.

Este método es útil cuando:
- ya existen varios hechos conocidos,
- se desea descubrir diagnósticos o recomendaciones,
- y se quiere explorar qué consecuencias se desprenden de la información disponible.

---

### Inferencia hacia Atrás
El enfoque **Backward Chaining** parte de una meta o consulta y trabaja en sentido inverso, verificando qué hechos deben cumplirse para demostrarla.

Este método es útil cuando:
- se desea responder una pregunta específica,
- no todos los hechos están inicialmente disponibles,
- y el sistema debe interactuar con el usuario para completar información faltante.

---

## ⚙️ Implementación Práctica

### Representación del Conocimiento
El notebook implementa una estructura modular para organizar el conocimiento del dominio:

```python
TValue
TAtom
TRule
TKnowledgeBase
TFactBase
```

Estas clases permiten representar:
- el estado lógico de cada proposición,
- el significado semántico de cada hecho,
- las reglas del sistema,
- la base de conocimiento,
- y la base de hechos con trazabilidad.

---

### Registro de Proposiciones y Reglas
El desarrollo incluye funciones para construir la base de conocimiento de manera ordenada:

```python
add_proposition(kb, symbol, meaning)
add_rule(kb, name, ant_symbols, cons_symbol)
```

Estas funciones permiten:
- registrar proposiciones del dominio,
- asociar significado natural a cada una,
- y definir reglas que relacionan condiciones con conclusiones.

---

### Motor de Inferencia
El sistema implementa las funciones centrales del razonamiento automático:

```python
forward(kb, fb)
backward(kb, fb, goal)
applies(kb, fb, rule)
deduce(kb, proposition)
```

Con ellas se logra:
- verificar qué reglas pueden activarse,
- derivar nuevos hechos,
- consultar objetivos concretos,
- y apoyar decisiones a partir de evidencia parcial.

---

### Consulta e Interacción
El notebook también integra mecanismos para interactuar con el usuario cuando no todos los hechos están disponibles:

```python
ask(...)
consult_kb(...)
consult_fb(...)
```

Esto permite que el sistema:
- pregunte por información faltante,
- registre respuestas en la base de hechos,
- y mantenga la trazabilidad de cada conclusión.

---

### Explicación de Resultados
Para que el sistema no solo concluya, sino que también **explique**, se incorporan funciones de trazabilidad:

```python
explain(...)
explain_chain(...)
```

Con esto se puede identificar:
- qué reglas se activaron,
- qué hechos las dispararon,
- y cómo se llegó a una determinada conclusión.

---

## 🐴 Dominio del Proyecto
El sistema está enfocado en el **manejo y cuidado de caballos, yeguas y potrancas en finca**.  
El conocimiento modelado considera variables como:
- fiebre,
- tos,
- secreción nasal,
- cólico,
- alimentación,
- calidad del pasto,
- vacunación,
- celo,
- gestación,
- y aptitud para monta.

Gracias a esta representación, el sistema puede apoyar escenarios como:
- detección de posibles problemas de salud,
- evaluación del estado general del animal,
- y verificación de condiciones reproductivas.

---

## 🧪 Escenarios de Demostración

### Escenario 1 — Diagnóstico de salud con Forward Chaining
Se toma como ejemplo un caballo con síntomas como fiebre, tos y secreción nasal.  
A partir de estos hechos iniciales, el motor aplica las reglas del sistema para llegar a conclusiones como:
- sospecha de gripe equina,
- necesidad de revisión veterinaria,
- y recomendación de reposo.

Este caso muestra cómo el sistema infiere nuevas conclusiones desde información conocida.

---

### Escenario 2 — Consulta reproductiva con Backward Chaining
Se plantea la pregunta de si una yegua es apta para monta.  
En este caso, el motor parte de la meta y solicita los hechos necesarios, como:
- signos de celo,
- vacunación al día.

Así se demuestra el uso del razonamiento orientado a objetivos y la interacción con el usuario cuando faltan datos.

---

## ▶️ Ejecución

El proyecto está desarrollado en formato **Jupyter Notebook (`.ipynb`)**, por lo que puede ejecutarse directamente en un entorno como Jupyter Notebook, JupyterLab o Google Colab.

### Requisitos recomendados
- Python 3.x
- Jupyter Notebook o JupyterLab

### Forma de ejecución
1. Abrir el archivo `.ipynb`.
2. Ejecutar las celdas en orden.
3. Revisar la salida de cada prueba, escenario y consulta.

---

## 📊 Aprendizajes Obtenidos
Durante el desarrollo de este proyecto se reforzaron conocimientos en:
- representación de conocimiento,
- lógica proposicional,
- construcción de bases de conocimiento,
- diseño de motores de inferencia,
- diferenciación entre forward y backward chaining,
- y explicación de resultados en sistemas inteligentes.

---

## 🔧 Mejoras Futuras
- Ampliar la base de conocimiento con más reglas del dominio equino.
- Incorporar pesos, prioridades o mecanismos de resolución de conflictos.
- Añadir una interfaz gráfica más amigable.
- Integrar persistencia de datos para guardar hechos y consultas.
- Expandir el sistema a otros animales de finca o a un contexto veterinario más amplio.

---

## 👨‍💻 Autores
Trabajo realizado por estudiantes de tercer semestre de Ingeniería en Inteligencia Artificial de la Escuela Colombiana de Ingeniería Julio Garavito:

- Andres Steeven Oyuela Mendez — andres.oyuela-m@mail.escuelaing.edu.co
- Juan David Rojas Heredia — juan.rojas-h@mail.escuelaing.edu.co

---

## 📌 Conclusión
Este proyecto demuestra cómo la inteligencia artificial simbólica puede aplicarse al manejo de conocimiento experto en un dominio real.  
A través de proposiciones, reglas e inferencia lógica, el sistema logra razonar sobre el estado de los équidos y generar conclusiones explicables, útiles y coherentes para apoyar decisiones en finca.
