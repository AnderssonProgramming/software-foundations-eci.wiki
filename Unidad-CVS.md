
# 📦 Unidad 1: Control de Versiones (CVS)
> **Línea de Fundamentos de Software** | *IS-FUNDAMENTOS-LEARNING*

---

## 🎨 1. El "Por Qué": Más que guardar archivos
Un sistema de control de versiones (CVS) es tu "máquina del tiempo" y tu "puente de comunicación". Resolvemos problemas críticos en **DOPO** y **MSYD**:
* 🚫 **Pérdida de historial:** Adiós a los archivos "proyecto_final_FINAL_v2.zip".
* ⚔️ **Conflictos de colaboración:** Evitamos que borres el trabajo de tu compañero al guardar.
* 🚀 **Líneas paralelas:** Experimenta sin miedo en ramas separadas.

---

## 🧠 2. S1: La Teoría Detrás del Código
### El Grafo Dirigido Acíclico (DAG) 🕸️
No veas a Git como una lista de archivos, míralo como un **Grafo**:
* **Vértices (Nodos):** Son **Versiones**. Estados completos e inmutables de tu proyecto.
* **Arcos (Flechas):** Relaciones de parentesco. Una versión "nace" de otra.



> [!IMPORTANT]
> **Inmutabilidad:** Una vez que creas una versión (commit), esta NUNCA se modifica. Si cambias algo, generas un nuevo vértice en el grafo.

---

## ✅ 3. S2: Buenas Prácticas (El Estándar de Oro)
Para que tu proyecto no colapse, sigue estas reglas de la línea:

### 🛡️ El Filtro Maestro (`.gitignore`)
Evita subir archivos de configuración del IDE o temporales. Crea un archivo `.gitignore` con este contenido:
```text
*
!*/
!*.doc
!*.java
!*.asta
!*.sql

```

### 🤝 Colaboración por Pares

* **Ramas por Apellido:** `git checkout -b gomez`.
* **Commits con Significado:** No uses "asdfg". Usa "feat: añade tabla Estudiante".

---

## 💻 4. S3: Herramientas y Acción

### El Triángulo de Git

1. **Workspace:** Donde escribes código.
2. **Repo Local:** Donde confirmas tus versiones.
3. **Repo Remoto (GitHub):** Donde el mundo (y tu pareja de proyecto) ve tu trabajo.

---

## 🎥 5. Práctica Guiada: ¡Dale al Play! 🎬

Aprende con ejemplos reales de nuestras materias. He preparado estos tutoriales paso a paso:

### ☕ Escenario DOPO (Programación)

¿Cómo manejar conflictos en lógica de objetos y archivos `.java`?

* **Video:** [[Control de Versiones en Java (DOPO)](https://youtu.be/turysdDQJRI)](https://youtu.be/turysdDQJRI)
* **Enfoque:** Ramas, `git pull` y resolución de conflictos en `sistema.java`.

### 🗄️ Escenario MYSD (Bases de Datos)

Manejo de scripts SQL y diagramas de base de datos.

* **Video:** [[Control de Versiones en SQL (MYSD)](https://youtu.be/t5W_g_uRRAE)](https://youtu.be/t5W_g_uRRAE)
* **Enfoque:** Trabajo paralelo en `esquema.sql` y sincronización con GitHub.

---

## 📚 6. Recursos para ser un Master

* 🎮 **[[Learn Git Branching](https://learngitbranching.js.org/)](https://learngitbranching.js.org/)**: Aprende Git jugando con el grafo de forma visual.
* 📖 **[[Documentación Git](https://git-scm.com/doc)](https://git-scm.com/doc)**: La biblia del control de versiones.

---

> [!TIP]
> **¿Dudas?** Recuerda que el comando `git status` es tu mejor amigo. Úsalo siempre para saber en qué parte del grafo estás parado.

---

**[[← Volver al Inicio](https://www.google.com/search?q=Home)](https://www.google.com/search?q=Home)** | **[[Siguiente Unidad: Pruebas Unitarias →](https://www.google.com/search?q=Unidad-Pruebas)](https://www.google.com/search?q=Unidad-Pruebas)**

```
