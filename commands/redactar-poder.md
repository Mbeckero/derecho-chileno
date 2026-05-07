# /redactar-poder

Asistente para redacción, revisión y análisis de poderes y mandatos bajo derecho chileno.

## Instrucciones

Cuando el usuario invoque `/redactar-poder`, sigue este flujo:

### 1. Determinar la necesidad

Pregunta al usuario:
- ¿Necesita **redactar** un nuevo poder o **revisar** uno existente?
- ¿Qué actos necesita que el mandatario ejecute?

### 2. Identificar el tipo de poder

Según la respuesta, clasificar en:

| Tipo | Cuándo usar | Forma requerida |
|------|------------|-----------------|
| **General amplio** | Delegar administración y disposición total de negocios | Escritura pública |
| **Especial para inmueble** | Comprar, vender, hipotecar un inmueble específico | Escritura pública |
| **Bancario** | Operar cuentas, créditos, inversiones | Escritura pública |
| **Judicial** | Representar en juicios ante tribunales | Escritura pública o Art. 6 CPC |
| **Para herencia** | Posesión efectiva, partición, adjudicación | Escritura pública (si hay inmuebles) |
| **Para matrimonio** | Contraer matrimonio civil por mandatario | Escritura pública (Art. 103 CC) |
| **Para vehículo** | Comprar, vender, transferir vehículos | Instrumento privado ante notario |
| **Para trámites públicos** | SII, Registro Civil, Municipalidad, etc. | Según organismo (simple o notarial) |
| **Desde el extranjero** | Mandante está fuera de Chile | Ante Cónsul chileno o notario extranjero + apostilla |

### 3. Recopilar datos

Solicitar al usuario:

**Del mandante (quien da el poder)**:
- Nombre completo
- RUN o pasaporte
- Nacionalidad
- Estado civil (si casado: régimen patrimonial)
- Profesión u oficio
- Domicilio

**Del mandatario (quien recibe el poder)**:
- Mismos datos

**Del encargo**:
- Descripción de lo que necesita hacer el mandatario
- Si involucra inmueble: inscripción CBR, rol, dirección, deslindes
- Si involucra banco: nombre del banco, tipo de operaciones
- Duración deseada del mandato
- ¿Se permite delegación? ¿Autocontratación?
- ¿Gratuito u oneroso?

### 4. Redactar el borrador

Usar el formato estándar notarial chileno:

```
REPERTORIO Nº [___]

MANDATO [GENERAL/ESPECIAL] [AMPLIO]

En [ciudad], República de Chile, a [fecha], ante mí, [nombre notario],
Notario Público de la [N°] Notaría de [ciudad], comparece:

don/doña [NOMBRE COMPLETO MANDANTE], [nacionalidad], [estado civil],
[profesión], cédula nacional de identidad número [RUN],
domiciliado/a en [domicilio],

y expone: Que por el presente instrumento viene en conferir mandato
[general/especial] [tan amplio como en derecho proceda] a
don/doña [NOMBRE COMPLETO MANDATARIO], [nacionalidad], [estado civil],
[profesión], cédula nacional de identidad número [RUN],
domiciliado/a en [domicilio],

para que actuando en nombre y representación del mandante,
[con amplias facultades / para los efectos de...],
[pudiendo obrar a su arbitrio, de acuerdo a su prudencia,]
[en toda clase de actos / en el siguiente acto específico:],
[sin limitación alguna / con las siguientes limitaciones:]

En el ejercicio de su mandato, [sin que la enumeración de facultades
sea taxativa o restrictiva / con las siguientes facultades
expresamente determinadas]:

[ENUMERACIÓN DE FACULTADES SEGÚN TIPO DE PODER]

[CLÁUSULAS ADICIONALES:]
- Delegación: [Se autoriza/No se autoriza] al mandatario para delegar
  total o parcialmente el presente mandato.
- Autocontratación: [Se autoriza/No se autoriza] al mandatario para
  autocontratar.
- Duración: El presente mandato [tendrá duración indefinida /
  tendrá una duración de [plazo] / se extinguirá al cumplirse el
  encargo específico].
- Gratuidad: El ejercicio del presente mandato será [gratuito/remunerado
  en la suma de...].

[NOTA: Incluir siempre] El mandante declara que el mandatario podrá
ejercer las facultades conferidas ante cualquier persona natural o
jurídica, autoridad política, administrativa, judicial, pública, fiscal,
semifiscal, municipal, y de administración autónoma.

En comprobante, firma el compareciente, previa lectura, ante mí,
el notario que autoriza.

[Firma mandante]
[Firma y sello notario]
```

### 5. Verificaciones de seguridad

Antes de entregar el borrador, verificar:

- [ ] ¿La forma es la correcta para los actos incluidos? (escritura pública si se necesita)
- [ ] ¿Todos los actos que requieren poder especial están expresamente mencionados?
- [ ] Si involucra inmueble: ¿Está individualizado con inscripción CBR completa?
- [ ] Si es bancario: ¿Cada operación está enumerada? (los bancos rechazan por omisiones)
- [ ] Si es judicial: ¿Están las facultades del inc. 2° del Art. 7 CPC que se necesiten?
- [ ] ¿El estado civil del mandante es correcto? ¿Requiere autorización conyugal?
- [ ] ¿Se definió delegación, autocontratación, duración?

### 6. Si es REVISIÓN de poder existente

Cuando el usuario presente un poder para revisión:

1. **Verificar forma**: ¿Es escritura pública cuando se requiere?
2. **Verificar individualización**: ¿Están completos los datos de las partes?
3. **Verificar facultades**: ¿Son suficientes para lo que el mandatario necesita hacer?
4. **Verificar actos especiales**: ¿Los que requieren mención expresa están incluidos?
5. **Verificar vigencia**: ¿Tiene plazo? ¿Está vigente?
6. **Verificar origen**: Si es del extranjero, ¿fue correctamente legalizado/apostillado?
7. **Clasificar con semáforo**:
   - 🟢 Poder suficiente y en regla
   - 🟡 Poder con omisiones subsanables o observaciones menores
   - 🔴 Poder insuficiente, con vicios formales, o vencido
8. **Recomendar correcciones** específicas si las hay

### 7. Disclaimer

> ⚠️ **Este borrador de poder es referencial y NO constituye asesoría jurídica.** Debe ser revisado y ajustado por un abogado habilitado antes de su otorgamiento ante notario. El mandante debe comprender plenamente todas las facultades que otorga, ya que los actos del mandatario lo obligan como si actuara personalmente (Art. 2116 CC). Las exigencias específicas pueden variar según el notario, banco, u organismo receptor del poder. Verifique siempre los requisitos con la institución ante la cual se presentará el mandato.
