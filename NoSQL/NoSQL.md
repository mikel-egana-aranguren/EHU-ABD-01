---
marp: true
paginate: true
header: "**Introducción a NoSQL**" 
footer: "![width:200px](../common_pictures/ehu.png)"
style: |
  section {
    align-content: start;
  }
  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  a.citelink {
    font-size: 0.5em;
    display: block;
    text-align: right;
  }
---

# Introducción a NoSQL

[GitHub/EHU-ABD-01/NoSQL](https://github.com/mikel-egana-aranguren/EHU-ABD-01/tree/main/NoSQL)

Mikel Egaña Aranguren

---

## Introducción a NoSQL

NoSQL: "Non-SQL", "Not only SQL"

---

## Modelo relacional

- Modelo mas común para BBDD: MySQL, PostgreSQL, Oracle, ...
- Tablas de filas y columnas, cada entidad una fila y cada atributo una columna
- Esquema que decribe la estructura de las tablas
- Relacionar diferentes tablas mediante claves
- SQL: Structured Query Language

---

## Modelo relacional (1970)

- Había pocas BBDD: bancos, grandes compañias, ...
- En entornos muy controlados
- Datos muy estructurados
- Cambiaban poco
- Muy centralizadas y aisladas, sin problemas de integración

---

## Aplicaciones web y móviles (2000)

- Crecimiento exponencial de datos
- Datos diversos, estructurados, semi-estructurados, y no estructurados
- Datos distribuidos
- La velocidad de respuesta se vuelve clave

---

## SQL vs NoSQL

- El modelo relacional no se adaptaba tan bien a las nuevas necesidades: velocidad, volumen, variedad
- Surgen nuevas BBDD adaptadas a necesidades específicas

---

## Principios Fundamentales de NoSQL

- Modelo de datos flexible (Schemaless)
- Escalabilidad horizontal
- Alta disponibilidad y rendimiento
- Soporte para datos no estructurados o semi-estructurados
- No necesariamente ACID (Atomicity, Consistency, Isolation, Durability): eventual consistency

---

## Tipos de BBDD NoSQL

- Documentos
- Grafos
- Vectores
- Key-value
- ...

---

## Documentos

- La unidad básica de almacenamiento es un documento entero (XML, YAML, JSON, BSON)
- [MongoDB](https://www.mongodb.com/), ...

---

## Grafos

- Grafo: conjunto de nodos y relaciones entre nodos
- Triple Stores que almacenan RDF (Resource Description Framework): [Virtuoso](https://virtuoso.openlinksw.com/), [Stardog](https://www.stardog.com/), [Amazon Neptune](https://aws.amazon.com/neptune/), [GraphDB](https://graphdb.ontotext.com/), ...
- BBDD para Labelled Property Graphs (LPGs): [Neo4J](https://neo4j.com/), ...

---

## Vectores

- Almacenan Embeddings, representaciones vectoriales numéricas de textos: por ejemplo el texto "Bilbo es la capital de Bizkaia" se puede representar en un un vector como [0.12, -0.44, 0.31, ..., 0.08]
- Han cobrado mucha importancia debido al auge de LLMs y arquitecturas tipo RAG (Retrieval Augmented Generation)
- [Chroma](https://www.trychroma.com/), [VectorDB](https://vectordb.com/), ...

---

## Key-value

- Modelo de datos clave-valor en un diccionario
- A veces se usan como base para otras BBDD ([RocksDB](https://rocksdb.org/) como base para BBDD grafos [Stardog](https://www.stardog.com/))
- [RocksDB](https://rocksdb.org/), [Redis](https://redis.io/), ...
