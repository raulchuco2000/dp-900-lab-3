# DP-900 Laboratorio 3: Azure Data non-relational

**Alumno:** [Gerson Raul Chuco Aguilar]
**Fecha:**  [25/06/2026]

---

## 📚 Teoría de la Ruta de Aprendizaje 3: Datos no relacionales en Azure

En esta ruta de aprendizaje exploramos los servicios de datos no relacionales de Microsoft Azure, diseñados para manejar grandes volúmenes de datos con esquemas flexibles y alta disponibilidad. Los conceptos clave incluyen:

### 1. Azure Storage
Una solución de almacenamiento en la nube altamente escalable y segura. Sus componentes principales son:
* **Azure Blob Storage:** Optimizado para almacenar cantidades masivas de datos no estructurados (imágenes, documentos, copias de seguridad). Soporta diferentes niveles de acceso (Hot, Cool, Archive).
* **Azure Files:** Recurso compartido de archivos en la nube accesible mediante el protocolo SMB (Server Message Block) estándar.
* **Azure Table Storage:** Almacén de claves y valores NoSQL para el desarrollo rápido con conjuntos de datos masivos semiestructurados.

### 2. Azure Cosmos DB
Es un servicio de base de datos NoSQL y relacional totalmente administrado para el desarrollo de aplicaciones modernas. Sus características principales son:
* **Distribución global:** Permite replicar datos en múltiples regiones de Azure de forma transparente.
* **Múltiples APIs:** Soporta varias interfaces de programación para adaptarse a diferentes modelos de datos:
    * *NoSQL (Core API):* Almacenamiento de documentos JSON.
    * *MongoDB:* Compatible con bases de datos de documentos de MongoDB.
    * *Cassandra:* Para datos de familias de columnas.
    * *Gremlin:* Para bases de datos basadas en grafos (relaciones complejas).
    * *Table:* Compatible con Azure Table Storage.

---

## 🛠️ Ejercicio 1: Explorar Azure Storage

**Objetivo:** Crear una cuenta de Azure Storage, configurar un contenedor y cargar un blob.

**Pasos realizados en el laboratorio:**
1.  **Creación de la cuenta de almacenamiento:** Me dirigí al Portal de Azure y aprovisioné una nueva cuenta de almacenamiento seleccionando la suscripción y el grupo de recursos correspondiente.
2.  **Creación de un contenedor:** Dentro de la cuenta de almacenamiento, navegué a la sección de "Contenedores" y creé uno nuevo asegurando el nivel de acceso público adecuado según las instrucciones.
3.  **Carga y gestión de un Blob:** Subí un archivo de prueba al contenedor y verifiqué sus propiedades.

**Evidencia del Ejercicio 1:**
> *Nota: A continuación se muestra la captura de pantalla de mi contenedor de Blob Storage creado en el portal de Azure.*
  
![Ejercicio 1 Azure Storage](https://github.com/user-attachments/assets/34403c1a-89c0-4b7d-bf80-5b787ab22c26)

---

## 🚀 Ejercicio 2: Explorar Azure Cosmos DB

**Objetivo:** Aprovisionar una cuenta de Cosmos DB, crear una base de datos con un contenedor, insertar elementos JSON y realizar consultas SQL.

**Pasos realizados en el laboratorio:**
1.  **Aprovisionamiento de Cosmos DB:** Creé un recurso de Azure Cosmos DB for NoSQL en el portal.
2.  **Creación de base de datos y contenedor:** Utilicé el *Data Explorer* (Explorador de datos) para crear una nueva base de datos y un contenedor, definiendo una clave de partición (`/categoryId`).
3.  **Inserción de datos (Items):** Creé un nuevo elemento (Item) en formato JSON representando un producto, asignándole un `id` único y los atributos correspondientes.
4.  **Consulta de datos:** Ejecuté una consulta SQL básica (`SELECT * FROM c`) para recuperar los documentos JSON almacenados.

**Evidencia del Ejercicio 2:**
> *Nota: A continuación se muestra la captura de pantalla de los resultados de mi consulta en el Data Explorer de Cosmos DB.*

![Ejercicio 2 Cosmos DB](https://github.com/user-attachments/assets/99c94ef1-e9ba-482a-a22d-92ef032e8c4f)

---
**Conclusión:**
La realización de estos laboratorios ha permitido comprender de forma práctica cómo aprovisionar servicios no relacionales en Azure, destacando la diferencia entre el almacenamiento de archivos masivos/objetos con Azure Storage y la gestión dinámica de documentos JSON con Cosmos DB.
