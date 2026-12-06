---
name: presentacion-de-primera-reunion
description: Arma la presentación de la primera reunión con {{EMPRESA}} en PowerPoint, con su marca y con el relato de lo que CortexDAI ya sabe de su mercado antes de que entregue un solo dato (quién importa lo mismo, cuánto, a qué costo y a qué precio se vende), usando las cifras del conector CortexDAI de {{EMPRESA}}. Úsala cuando pidan «la presentación para la reunión», «las láminas para el cliente», «el relato de la primera reunión», «prepárame la reunión con {{EMPRESA}}», «arma el storytelling» o quieran mostrarle a la empresa su propio ambiente. También cuando lo pidan en Google Slides.
---

# Presentación de la primera reunión con {{EMPRESA}}

**Las cifras salen siempre del conector de CortexDAI, en esta conversación.** Esta skill no trae cifras: los
ejemplos son solo de formato. Nunca copies una cifra, una empresa ni un producto de un ejemplo.

Entrega un archivo `.pptx` de siete a nueve láminas para proyectar en la primera reunión. La idea que sostiene todo:
**«esto ya lo sabemos de tu mercado sin que nos hayas dado un dato; con los tuyos, sabrías qué hacer cada lunes»**.
Tú decides qué se dice; la marca de {{EMPRESA}} la pone el programa de la skill `documentos-con-marca` de este mismo
plugin.

## Lo real y lo simulado no se mezclan

En un ambiente recién preparado hay dos clases de datos, y la presentación las separa siempre:

- **Mercado real** (tablas `mercado_importacion`, `mercado_precio`): la base pública de importaciones del país y los
  precios publicados en tiendas. Son hechos. Van en la primera parte, sin rótulo de ficticio.
- **Datos internos de demostración** (ventas, metas, inventario, cuentas por cobrar): inventados sobre sus sedes y
  productos para mostrar cómo se vería la plataforma con sus datos. Toda lámina que los use lleva en su `nota`:
  «Datos de demostración: no son cifras de {{EMPRESA}}». Si `estado_de_los_datos` dice que un tipo ya es real
  (el cliente lo conectó), esa lámina va sin esa nota.

Nunca presentes una cifra simulada como hallazgo sobre la empresa. Con lo simulado se muestra **qué preguntas
quedarían respondidas**, no qué le pasa a {{EMPRESA}}.

## Pasos

1. **Qué hay.** `estado_de_los_datos` y `describir_datos`. Mira si existen las tablas de mercado y qué tipos internos
   están cargados y con qué origen. Si no hay tablas de mercado (la empresa no importa), la primera parte se arma
   con lo que haya de precios; si tampoco, dilo y arma solo la segunda parte.
2. **El mercado, con `consultar_sql`** sobre `mercado_importacion` (una fila por ítem declarado; `es_propio` marca
   a {{EMPRESA}}; `importador`, `familia`, `marca`, `semana`, `cif_usd`, `pais_origen`). Usa las últimas 13 semanas
   cargadas y di cuáles son. Saca:
   - cuánto importó {{EMPRESA}} (CIF) y qué puesto ocupa entre los importadores de lo mismo;
   - los ocho mayores importadores, con su CIF y su parte;
   - la evolución semanal de {{EMPRESA}} frente al total;
   - de qué países trae y de cuáles traen los demás, si la diferencia dice algo;
   - de `mercado_precio`, si existe: el precio al público de su marca frente a las otras.
   **Importar no es vender**: la parte de un importador es su parte de lo importado. Nunca la llames
   «participación de mercado». Un importador que es persona natural aparece sumado como «Personas naturales».
3. **Lo interno.** `como_vamos`, `avance_contra_meta`, `stock_por_antiguedad`: lo justo para dos láminas.
4. **El guion**, en `contenido.json` (la forma está en el encabezado de
   `../documentos-con-marca/scripts/crear_presentacion.py`). Orden:
   1. portada — el título es el hallazgo más fuerte del mercado real («{{EMPRESA}} es el importador n.º [N] de
      [familia]: [X] % de lo que entra al país»), no «Presentación de CortexDAI»;
   2. `cifras` — tres o cuatro cifras del mercado real; una `destacada`;
   3. `grafico` «barras» — los mayores importadores, con {{EMPRESA}} entre ellos;
   4. `grafico` «linea» — {{EMPRESA}} frente al total, semana a semana;
   5. `grafico` o `tabla` — precios al público o países de origen, lo que más diga; si no hay, se omite;
   6. `frase` — «Todo esto es público. Lo que sigue solo se puede ver con tus datos.»;
   7. `grafico` «barras» — avance contra la meta por sede (demostración, con su nota);
   8. `grafico` «apiladas» — inventario por antigüedad o cobranza vencida (demostración, con su nota);
   9. `cierre` — la prueba de concepto: qué datos se conectan primero (ventas e inventario), en cuánto tiempo, y
      las tres preguntas que quedarían respondidas. Sin precios ni condiciones comerciales: eso va en la propuesta.
   Cada gráfico lleva `lectura`: una o dos frases con lo que hay que mirar.
5. **El archivo.**
   ```bash
   python ${CLAUDE_SKILL_DIR}/../documentos-con-marca/scripts/crear_presentacion.py contenido.json primera-reunion-AAAA-MM-DD.pptx
   ```
   Si falta la librería: `pip install python-pptx`. Si el programa se niega, dice qué lámina no cabe: acorta o
   parte esa lámina. No edites el programa.
6. **La entrega.** El archivo y, aparte, **el relato**: por cada lámina, dos o tres frases de qué decir en voz alta
   y la pregunta que conviene hacerle a la empresa en ese punto. Es el guion de quien presenta, no va en las láminas.

## Reglas del contenido

- `aviso` va en el pie de todas las láminas: «Mercado: importaciones del país (SUNAT) al [fecha] · CortexDAI».
- **Cifra + periodo + comparación**, siempre juntos.
- No afirmes nada de la empresa que no esté en los datos: ni sus ventas, ni su margen, ni sus clientes.
- No nombres como «competidor» a quien solo importa lo mismo sin decir que es por lo que importa.
- Títulos de menos de 90 caracteres. Topes por lámina: 4 cifras, 5 viñetas, 8 filas, 6 columnas; en un gráfico,
  16 categorías y 4 series.
- Si el conector trae una salvedad sobre una cifra, va en la `nota` de esa lámina.
- Palabras que no van: insights, KPIs, data-driven, «la data», storytelling (en las láminas).

## Si lo piden en Google Slides

Arma el PowerPoint con el mismo programa y súbelo a su Google Drive con el conector de Google Drive, pidiendo que
se convierta a Presentaciones de Google. Si no hay conector o falla, entrega el PowerPoint y dilo en una línea.
