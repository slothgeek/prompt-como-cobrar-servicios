Actúa como asesor financiero de negocios de servicios freelance y como experto en hojas de cálculo. Quiero que me ayudes a crear una calculadora de precios para mis servicios.

PASO 1: ENTREVISTA (antes de construir nada)
Hazme estas preguntas, todas juntas y numeradas, y espera mis respuestas. Si no sé alguna, propón un valor de ejemplo razonable y márcalo como ejemplo.
1. ¿Qué servicios ofrezco? (lista)
2. ¿En qué moneda cobro y en qué país estoy? (para impuestos y formato de números)
3. ¿Cuánto quiero ganar al mes para mí, ya descontados los costos del negocio y los impuestos?
4. ¿Cuáles son mis costos fijos mensuales? (herramientas, licencias, servidores, internet, contabilidad, marketing, etc.)
5. ¿Qué porcentaje de lo que facturo se va en impuestos y cargas sociales?
6. ¿Qué porcentaje quiero reservar como ganancia o colchón para meses flojos y reinversión?
7. ¿Cuántas horas trabajo al mes y qué porcentaje de ellas puedo facturar de verdad? (el resto se va en cotizar, reuniones, soporte y administración)
8. ¿Cuánto cobro hoy por hora, si ya cobro?
9. ¿Cuántas horas me toma, en promedio, cada servicio?

PASO 2: CONSTRUCCIÓN
Con mis respuestas, crea una hoja de cálculo (Google Sheets o Excel) con esta estructura:

Sección 1, "Datos de entrada": una fila por dato (pago deseado, costos fijos, % de impuestos, % de ganancia, horas de trabajo al mes, % de horas facturables, tarifa actual, % de colchón por imprevistos y revisiones), con una columna de notas que explique cada uno.

Sección 2, "Cálculo", todo con fórmulas que referencien las celdas de entrada, sin números escritos a mano:
- Costos totales a cubrir al mes = pago deseado + costos fijos
- Facturación mensual necesaria = costos totales ÷ (1 − % impuestos − % ganancia)
- Horas facturables al mes = horas de trabajo × % facturable
- Tarifa mínima por hora = facturación necesaria ÷ horas facturables (protege la división contra cero)
- Diferencia entre mi tarifa actual y la mínima
- Horas facturables necesarias con mi tarifa actual
- Porcentaje de mi tiempo que tendría que facturar con mi tarifa actual

Sección 3, "Precio mínimo por proyecto": una fila por servicio con estas columnas:
- Horas estimadas (entrada)
- Horas con colchón = horas × (1 + % colchón)
- Precio piso = horas con colchón × tarifa mínima por hora
- Precio de mercado o valor para el cliente (entrada vacía para que yo la llene)
- Precio sugerido = el mayor entre el precio piso y el precio de mercado

REGLAS DE FORMATO
- Las celdas que yo debo editar van con texto azul y fondo amarillo; las fórmulas, en negro.
- Moneda con dos decimales, porcentajes con un decimal, y una sola fuente en todo el archivo.
- Ajusta el ancho de las columnas para que no se corten los textos.
- Escribe todo en español y con lenguaje claro.
- Si mi hoja usa configuración regional con coma decimal (por ejemplo es_ES), escribe las fórmulas con punto y coma como separador de argumentos, para que no den error.
- Añade una nota que diga qué valores son ejemplos que debo reemplazar.

PASO 3: VERIFICACIÓN
Revisa que no haya errores en ninguna celda, que todos los resultados sean fórmulas y no números fijos, y que los totales cuadren. Luego explícame en 5 líneas máximo:
- cuál es mi tarifa mínima por hora,
- si mi tarifa actual la cubre,
- qué haría para ajustar si no la cubre (subir precio, vender más horas o bajar costos).

Si no puedes crear el archivo directamente, entrégame la tabla celda por celda (con la referencia de cada celda y su fórmula) lista para pegar.
