# /revisar-contrato

Revisión cláusula por cláusula de contratos bajo derecho civil chileno.

## Instrucciones

Cuando el usuario invoque `/revisar-contrato`, sigue este flujo:

### 1. Identificar el documento

- Busca el contrato en el workspace (archivos .pdf, .docx, .txt)
- Si no hay archivo, pide al usuario que lo proporcione
- Identifica el tipo de contrato: compraventa, promesa, arrendamiento, prestación de servicios, sociedad, mandato, cesión, etc.

### 2. Cargar el playbook

- Busca configuración local en `derecho-chileno.local.md`
- Si no existe, usa los estándares generales del derecho civil chileno
- Si procedes con estándares genéricos, indícalo claramente

### 3. Análisis sistemático

Revisa el contrato cubriendo como mínimo:

#### A. Elementos esenciales (Art. 1444 CC)
- ¿Están presentes todos los elementos de la esencia del contrato?
- ¿Se cumplen los requisitos de existencia? (voluntad, objeto, causa, solemnidades si aplica)
- ¿Se cumplen los requisitos de validez? (voluntad sin vicios, capacidad, objeto lícito, causa lícita)

#### B. Partes contratantes
- Identificación completa (RUT, domicilio, estado civil, régimen patrimonial)
- Capacidad legal (mayores de edad, interdictos, personas jurídicas con poderes vigentes)
- Representación: ¿los poderes son suficientes? ¿Están vigentes?
- Si hay sociedad conyugal: ¿se requiere autorización del cónyuge? (Art. 1749, 1754 CC)

#### C. Objeto del contrato
- Determinación o determinabilidad del objeto
- Licitud del objeto
- Si es inmueble: individualización completa (dirección, rol, deslindes, superficie, inscripción)
- Cabida: ¿venta ad corpus o según cabida? Implicancias del Art. 1831-1836 CC

#### D. Precio y condiciones económicas
- Determinación del precio (moneda, UF, pesos)
- Forma de pago y plazos
- Reajustabilidad e intereses
- Cláusula penal: monto, proporcionalidad, acumulación con indemnización (Art. 1537 CC)
- Arras: ¿son de retractación o de garantía? (Art. 1803-1805 CC)

#### E. Obligaciones de las partes
- Obligaciones de dar, hacer, no hacer
- Plazos de cumplimiento
- Condiciones suspensivas o resolutorias
- Obligación de saneamiento (evicción y vicios redhibitorios)

#### F. Cláusulas de término y resolución
- Causales de terminación
- Resolución por incumplimiento (Art. 1489 CC — condición resolutoria tácita)
- Pacto comisorio simple vs. calificado
- Plazos para subsanar incumplimientos

#### G. Cláusulas especiales según tipo
**Compraventa de inmuebles:**
- Alzamiento de gravámenes previo a escrituración
- Inscripción en CBR y plazo
- Entrega material vs. entrega legal
- Certificados requeridos (deuda municipal, contribuciones, no expropiación)

**Promesa de compraventa:**
- Cumplimiento de requisitos Art. 1554 CC (los 4 requisitos copulativos)
- Plazo o condición para celebrar contrato prometido
- Especificación del contrato prometido

**Arrendamiento:**
- Plazo y renovación (Ley 18.101)
- Renta y reajustabilidad
- Garantía/mes de garantía
- Obligaciones de restitución
- Subarriendo y cesión
- Desahucio y plazos legales

**Prestación de servicios:**
- Alcance de los servicios
- Propiedad intelectual de los entregables
- Confidencialidad
- Responsabilidad profesional

#### H. Jurisdicción y resolución de controversias
- Tribunales competentes
- Domicilio especial (Art. 69 CC)
- Arbitraje vs. justicia ordinaria
- Tipo de árbitro (arbitrador, derecho, mixto)

#### I. Aspectos tributarios
- IVA en la operación (si aplica)
- Impuesto a la renta en ganancias de capital
- Contribuciones de bienes raíces
- Retenciones aplicables

### 4. Sistema de clasificación

Para cada cláusula, clasifica usando tres niveles:

🟢 **CONFORME** — Se ajusta a derecho y protege adecuadamente los intereses
- Nota breve de por qué es conforme

🟡 **OBSERVACIÓN** — Requiere atención o ajuste menor
- Incluir: riesgo de no modificar, sugerencia de redacción alternativa
- Referencia al artículo legal aplicable

🔴 **ALERTA** — Riesgo significativo, posible nulidad, o cláusula abusiva
- Incluir: consecuencia legal concreta, artículo infringido, acción recomendada
- Si puede generar nulidad absoluta o relativa, indicar cuál y por qué

### 5. Resumen ejecutivo

Al final, entregar:

1. **Resumen de hallazgos**: Conteo de 🟢/🟡/🔴
2. **Riesgos principales**: Los 3 riesgos más relevantes ordenados por gravedad
3. **Acciones recomendadas**: Lista priorizada de cambios sugeridos
4. **Cláusulas faltantes**: Cláusulas estándar que no están presentes y deberían incluirse
5. **Nota de disclaimer**: "Este análisis es una herramienta de apoyo y no reemplaza la asesoría de un abogado habilitado. Las conclusiones deben ser verificadas por un profesional del derecho."

### 6. Redlines sugeridos

Si el usuario lo solicita, generar redacción alternativa para las cláusulas marcadas 🟡 y 🔴, citando el fundamento legal de cada cambio.
