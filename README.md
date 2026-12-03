# Búsqueda por interpolación

Proyecto integrador final: una aplicación en Next.js para buscar usuarios por id con **búsqueda por
interpolación** y medir cómo cambia su rendimiento según la distribución de los datos.

## Qué hace

- **Buscar un usuario** por id en una lista de 10,000 usuarios. Hay dos listas, en pestañas: una con
  ids secuenciales y otra con ids no secuenciales. La app muestra en qué posición está el usuario y
  cuántas estimaciones necesitó el algoritmo.
- **Ver la lista** completa de la pestaña activa en una ventana (la tabla solo se genera mientras
  está abierta).
- **Medir el rendimiento** con listas de 1,000, 10,000 y 100,000 elementos, comparando ids
  repartidos de forma pareja contra ids que crecen de forma exponencial: promedio de estimaciones y
  microsegundos por búsqueda.

## El algoritmo

La búsqueda por interpolación es una variante de la búsqueda binaria. En lugar de mirar siempre el
centro, estima dónde debería estar el objetivo según qué tan cerca está de cada extremo:

```
posición = bajo + (objetivo − lista[bajo]) · (alto − bajo) / (lista[alto] − lista[bajo])
```

Con datos repartidos de forma pareja encuentra el elemento en O(log log n) estimaciones en promedio;
con datos muy desiguales puede degradarse hasta O(n). La lista debe estar ordenada.

La implementación está en [`lib/busqueda.ts`](lib/busqueda.ts) y la interfaz y las mediciones en
[`app/page.tsx`](app/page.tsx).

## Correrlo

```bash
npm install
npm run dev     # http://localhost:3000
npm test        # pruebas del algoritmo
```

## Estructura

```
app/page.tsx                        interfaz, búsqueda y mediciones
lib/busqueda.ts                     búsqueda por interpolación
lib/busqueda.test.mjs               pruebas (node --test)
data/usuarios.json                  10,000 usuarios con ids secuenciales
data/usuarios-no-secuenciales.json  10,000 usuarios con ids no secuenciales
```
