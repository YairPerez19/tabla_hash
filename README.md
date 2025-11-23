# 🔑 Ordenación de Datos usando HashMap Ordenado (TreeMap) en Java

> Este proyecto demuestra cómo utilizar la clase **TreeMap** de Java para leer datos no ordenados de un archivo de texto, y automáticamente ordenarlos basándose en sus claves (Keys) al almacenarlos.

## 📋 Tabla de Contenidos

* [Concepto Clave: TreeMap](#-concepto-clave-treemap)
* [Instrucciones de Uso](#-instrucciones-de-uso)
* [Ejemplo de Funcionamiento](#-ejemplo-de-funcionamiento)

---

## 🧠 Concepto Clave: TreeMap

El código utiliza **`java.util.TreeMap`**, que es una implementación de la interfaz **`SortedMap`** en Java. A diferencia de `HashMap` (que no garantiza ningún orden), `TreeMap` ordena automáticamente sus entradas según el **orden natural** de las claves (si son `Integer`, las ordena numéricamente; si son `String`, las ordena alfabéticamente).

### Características

| Característica | Detalle |
| :--- | :--- |
| **Estructura** | Basada en un **Árbol Binario de Búsqueda Rojo-Negro** (Red-Black Tree). |
| **Ordenación** | Automática por la clave (`Key`). |
| **Complejidad** | El tiempo para operaciones básicas (`get`, `put`, `remove`) es $O(\log n)$. |
| **Uso** | Ideal cuando se necesita acceder o iterar sobre las entradas en orden ascendente de la clave. |

---

## 🛠️ Instrucciones de Uso

Esta aplicación lee pares clave-valor de un archivo, los almacena en un `TreeMap` (ordenando las claves) y escribe el resultado ordenado en un archivo de salida.

### Requisitos

Necesitas tener instalado el **Java Development Kit (JDK 8 o superior)**.

### 1. Preparar el Archivo de Entrada

El programa espera que exista un archivo llamado `entrada_ordenacionhash.txt` en el mismo directorio de ejecución. Cada línea debe contener un par **Clave:Valor**.

* **Nombre del Archivo:** `entrada_ordenacionhash.txt`
* **Formato:** `[Clave numérica]: [Valor de texto]` (un par por línea)

**Ejemplo de contenido para `entrada_ordenacionhash.txt` (desordenado):**