# Problema 3: Control de Inventario y Reabastecimiento

Solución desarrollada en **Python** bajo el enfoque de programación estructurada para la **Fase 5 – Evaluación Final POA** del curso **Fundamentos de Programación (213022)** de la Universidad Nacional Abierta y a Distancia (UNAD).

## Descripción del problema

A partir de una matriz de inventario con el formato:

`[Código del artículo, Nombre del artículo, Stock actual, Stock mínimo requerido]`

el programa determina cuántas unidades deben pedirse de cada artículo aplicando la siguiente lógica de negocio:
- Si `stock_actual < stock_minimo`, la cantidad a pedir es `stock_minimo - stock_actual`.
- Si `stock_actual >= stock_minimo`, la cantidad a pedir es `0`.

## Funcionalidades principales

- **Matriz inicial:** Carga una lista anidada con 6 artículos (cumpliendo el mínimo de 5).
- **Visualización previa:** Muestra el inventario registrado antes de agregar o actualizar artículos, evitando códigos duplicados o confusiones.
- **Agregar y actualizar artículos:** Permite sumar nuevos registros y modificar datos de artículos existentes (conservando valores actuales si se deja el campo en blanco).
- **Validación de entradas:** Controla entradas no numéricas, valores negativos y campos vacíos para evitar interrupciones en la ejecución.
- **Reporte de reabastecimiento:** Recorre la matriz y muestra cada artículo, su cantidad exacta a solicitar y el total general de unidades por pedir.

## Estructura del repositorio

- `inventario_reabastecimiento.slnx`: Código fuente en Python con la solución estructurada.
- `README.md`: Documentación general del proyecto.

## Cómo ejecutar el programa

1. Asegúrate de tener **Python 3** instalado en tu equipo.
2. Clona o descarga este repositorio y abre una terminal en la carpeta del proyecto.
3. Ejecuta el archivo:

```bash
python inventario_reabastecimiento.slnx
