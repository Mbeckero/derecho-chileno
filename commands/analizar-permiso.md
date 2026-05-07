# /analizar-permiso

Análisis de permisos municipales bajo la Ley General de Urbanismo y Construcciones (LGUC) y la Ordenanza General de Urbanismo y Construcciones (OGUC).

## Instrucciones

Cuando el usuario invoque `/analizar-permiso`, sigue este flujo:

### 1. Identificar el tipo de trámite

Pregunta o identifica cuál de estos procedimientos aplica:

| Tipo | Base legal |
|------|-----------|
| Permiso de edificación | Art. 116 LGUC, Art. 5.1.1 y ss. OGUC |
| Permiso de obra menor | Art. 5.1.2 OGUC |
| Regularización de edificación | Art. 5.1.4 OGUC (construcciones anteriores a 1959 o al PRC) |
| Regularización Ley 20.898 | Ley 20.898 (viviendas hasta 90 m², ampliada por Ley 21.473) |
| Subdivisión de terreno | Art. 65 LGUC, Art. 3.1.3 OGUC |
| Fusión de terrenos | Art. 63 LGUC |
| Loteo | Art. 65 LGUC (requiere urbanización) |
| Cambio de destino | Art. 116 LGUC |
| Recepción definitiva | Art. 144 LGUC |
| Demolición | Art. 148 LGUC |
| Anteproyecto | Art. 5.1.5 OGUC |

### 2. Verificar requisitos previos

#### A. Del terreno
- Rol de avalúo (SII)
- Certificado de informaciones previas (CIP) — Art. 116 LGUC
- Certificado de número
- Certificado de no expropiación
- Uso de suelo permitido según Plan Regulador Comunal (PRC) o Intercomunal
- Zona del PRC: residencial, mixta, equipamiento, industrial, etc.
- Normas urbanísticas aplicables: coeficiente de constructibilidad, ocupación de suelo, alturas, rasantes, distanciamientos, densidad

#### B. Del propietario
- Título de dominio inscrito en CBR
- Certificado de dominio vigente
- Si hay copropiedad: autorización de todos los copropietarios
- Si hay sociedad conyugal: autorización del cónyuge (Art. 1749 CC)
- Si es persona jurídica: poderes vigentes del representante

#### C. Del proyecto (si aplica)
- Arquitecto patrocinante habilitado
- Cálculo estructural por ingeniero civil
- Estudio de mecánica de suelos (si corresponde)
- Informe sanitario (alcantarillado, agua potable)
- Evaluación de impacto vial (si corresponde por escala)
- Informe de riesgos (zonas inundables, remoción en masa)

### 3. Análisis de normativa urbanística

#### Normas de la LGUC que aplican
- **Título II**: Planificación urbana (nacional, regional, intercomunal, comunal)
- **Título III**: Construcción (permisos, inspecciones, recepciones)
- **Art. 55**: Construcciones fuera del límite urbano
- **Art. 116**: Requisitos para obtener permiso de edificación
- **Art. 116 bis**: Revisores independientes
- **Art. 144**: Recepción definitiva de obras

#### Normas de la OGUC que aplican
- **Capítulo 1, Título 2**: Normas urbanísticas (definiciones clave)
- **Capítulo 2, Título 2**: Uso de suelo
- **Capítulo 4, Título 2**: Coeficientes y estándares
- **Capítulo 5, Título 2**: Estacionamientos
- **Título 4**: Arquitectura (habitabilidad, accesibilidad, seguridad)
- **Título 5**: Procedimiento administrativo

#### Circulares DDU relevantes
- Identificar circulares DDU del MINVU que apliquen al caso
- Verificar si hay interpretaciones de la División de Desarrollo Urbano pertinentes
- Notar cambios normativos recientes que puedan afectar

### 4. Análisis de cumplimiento

Para cada norma aplicable, evalúa:

🟢 **CUMPLE** — El proyecto/trámite satisface el requisito
🟡 **REQUIERE VERIFICACIÓN** — Necesita documentación adicional o aclaración técnica
🔴 **NO CUMPLE / RIESGO** — Incumplimiento detectado o impedimento legal

### 5. Cálculos urbanísticos (si hay datos suficientes)

Si el usuario proporciona datos del terreno y proyecto, calcular:

- **Coeficiente de constructibilidad**: Superficie edificada / Superficie terreno
- **Ocupación de suelo**: Superficie de primer piso / Superficie terreno
- **Altura máxima**: En metros y pisos, considerando rasantes
- **Rasantes**: Calcular envolvente según Art. 2.6.3 OGUC
- **Distanciamientos**: Según zona y tipo de edificación
- **Estacionamientos requeridos**: Según uso y comuna
- **Densidad**: Viviendas/hectárea si aplica

### 6. Resultado

Entregar:

1. **Tipo de permiso requerido** y base legal
2. **Checklist de documentos** necesarios para ingresar a la DOM
3. **Observaciones normativas** con clasificación 🟢/🟡/🔴
4. **Riesgos identificados**: Posibles causales de rechazo o demora
5. **Recomendaciones**: Pasos a seguir, documentos pendientes
6. **Plazos legales**: Tiempos de la DOM para pronunciarse (Art. 118 LGUC: 30 días hábiles)
7. **Recursos disponibles**: Si el permiso es denegado — reconsideración, SEREMI MINVU, tribunales

### 7. Disclaimer

"Este análisis es una herramienta de apoyo y no reemplaza la consulta con un arquitecto patrocinante ni con la Dirección de Obras Municipales correspondiente. Los requisitos específicos pueden variar según la comuna y el Plan Regulador Comunal vigente."
