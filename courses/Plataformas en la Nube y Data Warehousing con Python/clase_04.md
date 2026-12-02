# Notas de Clase: Ingeniería de Datos en Plataformas en la Nube y Data Warehousing con Python (Sesión 4)

## 1. Laboratorio Práctico: Pub/Sub y BigQuery
**Entorno:** Google Colab (`Lab2_Adicional_PubSub_BigQuery.ipynb`)
**Objetivo:** Recorrido completo de una cola en la nube.

**Flujo de trabajo (Streaming de datos):**
1. **Publicar:** Envío de mensajes.
2. **Escuchar:** Suscripción y recepción.
3. **Persistir:** Almacenamiento de los datos.
4. **Consultar:** Análisis de los datos.

**Herramientas:**
*   **Google Cloud Pub/Sub:** Herramienta de mensajería (conecta con el concepto abstracto de colas **FIFO**).
*   **Google BigQuery:** Destino analítico (Data Warehouse).

---

## 2. Las dos preguntas de todo dato (Cap. 3)
Cualquier proyecto de datos se reduce a resolver dos cosas:

1. **¿Dónde lo guardo? (Almacenamiento)**
   *   **Concepto:** **Data Lake**.
   *   **Características:** Archivos crudos, baratos y masivos.
   *   **Ejemplos:** AWS S3, Google Cloud Storage (GCP).
2. **¿Cómo lo consulto? (Analítica)**
   *   **Concepto:** **Data Warehouse** (DWH).
   *   **Características:** Datos listos para analizar con SQL rápido.
   *   **Ejemplos:** AWS Redshift, Google BigQuery.

**💡 El objetivo principal:** Lograr que una consulta cueste **centavos en vez de dólares**.

---

## 3. En la práctica: SDKs en Python (GCP vs AWS)
La lógica de operaciones (subir, leer, listar, borrar) es la misma, solo cambia el SDK.

**Opción A: GCP - Cloud Storage**
```python
from google.cloud import storage

cli = storage.Client(project="mi-proyecto")
bucket = cli.bucket("mi-data-lake")

# Subir
blob = bucket.blob("entrada/ventas.csv")
blob.upload_from_filename("ventas.csv")

# Leer
blob.download_to_filename("copia.csv")
```

**Opción B: AWS - S3 (usando `boto3`)**
```python
import boto3

s3 = boto3.client("s3")

# Subir
s3.upload_file("ventas.csv",
               "mi-data-lake",
               "entrada/ventas.csv")

# Leer
s3.download_file("mi-data-lake",
                 "entrada/ventas.csv",
                 "copia.csv")
```

---

## 4. La Idea Clave: Por filas vs Por columnas
Entender esto explica por qué un Data Warehouse vuela para analítica.

*   **Por filas (Transaccional / OLTP):** Los datos se guardan juntos por registro (`fila1: id, nombre, edad, ciudad...`). Para calcular `SUM(edad)`, la base de datos tiene que leer **TODO** el registro. Es ineficiente para grandes volúmenes.
*   **Por columnas (Warehouse / OLAP):** Los datos se guardan agrupados por tipo de dato (`edad`, `id`, `nombre`, `ciudad`). Para calcular `SUM(edad)`, lee **SOLO** esa columna.

**💡 Conclusión:** Por eso un Data Warehouse responde `SELECT SUM(edad)` sobre millones de filas en segundos: **solo toca la columna que necesita**.

---

## 5. Comparativa de Data Warehouses en la Nube
| Característica | Azure Synapse | Redshift (AWS) | BigQuery (GCP) |
| :--- | :--- | :--- | :--- |
| **Modelo** | Lake + DWH unificado | DWH distribuido | Serverless |
| **Gestión** | Parcial | Total / clusters | Cero servidores |
| **Escala** | Manual o auto | Por demanda | Ilimitada |
| **Costo** | Por hora/consumo | Por nodo | **Por TB escaneado** |
| **Ideal para** | Empresa híbrida | Ecosistema AWS | **Analítica y ML** |

---

## 6. Optimización de Costos en SQL
**La misma respuesta, distinto costo.**

**🔴 Caro (escanea todas las columnas):**
```sql
SELECT *
FROM ventas
WHERE fecha_venta = '2025-06-08';
-- Lee las 50 columnas de ese día
```

**🟢 Barato (solo lo necesario):**
```sql
SELECT region, SUM(total)
FROM ventas
WHERE fecha_venta = '2025-06-08'
GROUP BY region;
-- Lee 2 columnas, 1 partición
```

**💡 Regla de oro:** Evitar `SELECT *` en la nube. BigQuery cobra por TB escaneado; seleccionar solo lo necesario y filtrar por particiones (fechas) reduce el costo a una fracción.

---

## 7. Preguntas Extra: ¿Se pueden indexar tablas en BigQuery?
En BigQuery no se indexa de la forma tradicional para un `WHERE` normal (para eso están las particiones y clústeres). Los índices existentes son para búsquedas avanzadas:

*   **Search Index:** Para buscar palabras en textos o JSON (función `SEARCH`).
*   **Vector Index:** Para búsquedas de similitud / Machine Learning.

**Costos asociados:**
*   **Procesamiento (Creación/Mantenimiento):** Generalmente gratis bajo ciertos límites de la organización. Si se supera, se pagan *slots* (reservas de cómputo).
*   **Almacenamiento:** **Sí, se cobra**. El índice activo ocupa espacio físico.
*   **¿Para qué sirven?** Aunque suman costos de almacenamiento, su valor es que **reducen los costos de consulta** al evitar escanear datos innecesarios (alineado con el cobro por TB escaneado).

---

## 8. Puntos Clave de la Sesión
*   La arquitectura moderna separa el almacenamiento barato (Data Lake) del cómputo rápido (Data Warehouse columnar).
*   Entender la diferencia entre guardar por filas (transaccional) y por columnas (analítico) es vital para diseñar tablas eficientes.
*   En la nube, la eficiencia del código SQL se traduce directamente en dinero ahorrado (evitar `SELECT *`).
*   El streaming de datos (como Pub/Sub hacia BigQuery) es la base de los pipelines event-driven.