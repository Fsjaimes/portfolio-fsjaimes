---
titulo: Hálito
resumen: "El calor y el aire de Bucaramanga, hora a hora, sobre un mapa 3D: datos abiertos del IDEAM, la CDMB y el satélite Landsat."
rol: Ingeniero de datos y desarrollador full stack
fecha: 2026-11-28
orden: 0
destacado: true
stack: [Python, FastAPI, PostgreSQL, Vue 3, MapLibre]
agentes: [Claude Code]
repo: https://github.com/Fsjaimes/Halito
url: https://halito-60e.pages.dev
frase: Clima y aire de Bucaramanga en un mapa 3D
miniatura: /miniaturas/halito.jpg
---

## Qué hace

Reúne en un mapa 3D del área metropolitana de Bucaramanga los datos públicos de clima, calidad del aire y temperatura del suelo. Tiene una línea de tiempo que se reproduce hora a hora, un mapa de islas de calor hecho con imágenes satelitales y la detección automática de episodios de calor, contaminación y aguaceros.

## Cómo está construido

Un pipeline en Python descarga de forma incremental 1,5 millones de observaciones horarias de 12 estaciones desde datos.gov.co, las limpia y las guarda en PostgreSQL con TimescaleDB y PostGIS. Otro proceso lee 248 imágenes Landsat, quita las nubes y resume el calor del suelo en hexágonos H3. Una API en FastAPI sirve los datos y la interfaz está hecha con Vue 3 y MapLibre GL. La demo es un sitio estático en Cloudflare Pages.

## Lo que resolví

Los datos públicos no venían limpios: el IDEAM cambió de zona horaria sin avisar, una estación sumaba la lluvia de dos sensores y la CDMB perdió el separador decimal durante dos años. Cada caso quedó detectado, corregido y cubierto con tests.
