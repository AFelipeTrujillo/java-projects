# Java: Fundamentos y Ecosistema

Repositorio de notas personales sobre el aprendizaje de Java, cubriendo desde su historia hasta su arquitectura técnica.

## Enlaces de Interés
* [Curso 2025 (YouTube)](https://www.youtube.com/playlist?list=PLU8oAlHdN5BktAXdEVCLUYzvDyqRQJ2lk)
* [Índice TIOBE](https://www.tiobe.com/tiobe-index/) - Popularidad del lenguaje.
* [Tecnoempleo](https://www.tecnoempleo.com/) - Mercado laboral.
* [Píldoras Informáticas](https://www.pildorasinformaticas.es/) - Recursos extra.

---

## Arquitectura y Funcionamiento
Java es un lenguaje **híbrido** (compilado e interpretado), lo que permite el lema: *"Write Once, Run Anywhere"* (Escríbelo una vez, ejecútalo en cualquier lugar).

### El proceso de ejecución:
1.  **Código Fuente:** Archivos con extensión `.java`.
2.  **Compilación:** El comando `javac` transforma el código en **Bytecode** (archivos `.class`).
3.  **Interpretación:** La **JVM (Java Virtual Machine)** traduce el Bytecode a lenguaje de máquina según el Sistema Operativo.
4.  **Optimización JIT:** El compilador *Just-In-Time* mejora el rendimiento en tiempo real convirtiendo partes críticas a código nativo.



### Componentes Clave:
* **JDK (Java Development Kit):** Herramientas para desarrollar (Compilador + JRE).
* **JRE (Java Runtime Environment):** Entorno necesario para ejecutar aplicaciones Java.
* **JVM (Java Virtual Machine):** La máquina virtual que garantiza la independencia del hardware.

---

## Definiciones Técnicas
* **Archivos JAR**: Ejecutables y paquetes distribuibles que agrupan archivos `.class`.
* **Swing**: Librería clásica para interfaces de usuario (GUI).
* **JavaFX**: Evolución moderna de Swing para crear interfaces ricas y dinámicas.
* **Jakarta EE**: Sucesora de Java EE. Conjunto de estándares para aplicaciones empresariales (servidores, bases de datos, web).
* **JavaBean**: Estándar de diseño para clases reutilizables. Requisitos:
    * Constructor público sin argumentos.
    * Atributos privados con métodos **Getters** y **Setters**.
    * Implementar la interfaz `Serializable`.

---

## Historia
* **Origen (1991):** Creado por **Sun Microsystems** (liderado por James Gosling).
* **Objetivo:** Necesidad de un lenguaje agnóstico al hardware (originalmente para electrodomésticos).
* **Evolución del nombre:** Inicialmente llamado **OAK**, luego renombrado a **Java** (en honor al café que consumía el equipo).
* **Actualidad:** Propiedad de **Oracle Corporation** desde 2010.

---

## Características Principales
* **Orientación a Objetos:** Todo se basa en clases y objetos.
* **Gestión de Memoria:** Utiliza el **Garbage Collector** (Recolector de Basura) para liberar memoria automáticamente, evitando fugas (*memory leaks*).
* **Tipado Fuerte:** Los errores de tipo se detectan mayormente en compilación.
* **Compatibilidad hacia atrás:** El código escrito en versiones antiguas suele funcionar en versiones modernas sin cambios drásticos.
* **Multihilo (Multithreading):** Capacidad nativa para ejecutar varias tareas en paralelo.

---

## Avance
https://www.youtube.com/watch?v=wWCdvXN4qAQ&list=PLU8oAlHdN5BktAXdEVCLUYzvDyqRQJ2lk&index=5