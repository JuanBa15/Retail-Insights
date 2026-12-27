# Retail Insights

Proyecto personal de Power BI para analizar ventas, rentabilidad y devoluciones de una cadena ficticia de tecnología en Perú durante 2025. Utiliza 6,100 transacciones sintéticas.

## Contenido

- `Retail Insights/Retail Insights.pbip` — proyecto de Power BI Desktop.
- `Retail Insights/Retail Insights.Report/` — páginas y visualizaciones.
- `Retail Insights/Retail Insights.SemanticModel/` — tablas, relaciones, medidas DAX y consultas Power Query.
- `data/` — archivos CSV del modelo.

## Abrir el proyecto

1. Instala Power BI Desktop.
2. Abre `Retail Insights/Retail Insights.pbip`.
3. En Transformar datos, abre el Editor avanzado de cada consulta y actualiza la ruta de `File.Contents` para que apunte al CSV correspondiente dentro de `data/`.
4. Pulsa Cerrar y aplicar y luego Actualizar.

Las rutas incluidas corresponden al equipo donde se creó el proyecto. Si descargas el repositorio, debes configurar la ubicación local de los CSV.

## Modelo de datos

Ventas se relaciona de muchos a uno con Productos, Tiendas y Calendario. Cada fila representa una transacción de un producto. El valor Devuelto igual a 1 identifica una devolución completa. Las ventas netas y los costos excluyen las transacciones devueltas.

## Informe

- Resumen comercial — ventas netas, utilidad bruta, margen, ticket promedio y comparaciones por mes y tienda.
- Rentabilidad — utilidad por categoría y detalle por producto.
- Canales y devoluciones — ventas por canal y tasa de devoluciones por categoría.

Las medidas DAX se encuentran en la tabla Ventas. La tasa de devoluciones divide las transacciones devueltas entre todas las transacciones. El margen bruto divide la utilidad bruta entre las ventas netas.
