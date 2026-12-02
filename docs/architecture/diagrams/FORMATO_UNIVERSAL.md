# Propuesta de formato universal para el proyecto SCE

**Estado:** borrador local para revisión; no es todavía un acuerdo de todos los equipos ni un cambio integrado en el repositorio oficial.  
**Corte revisado:** 30 de noviembre de 2026, rama develop, commit 38c99499b498fc1f067bfe489e6d628b3cbe34b7.  
**Destino sugerido si se aprueba:** docs/architecture/diagrams/FORMATO_UNIVERSAL.md.

## Propósito y fuentes

La guía propone una sola forma de organizar, nombrar, presentar y revisar los documentos y diagramas de todos los módulos. La meta es que el repositorio se lea como un sistema integrado y que cada equipo pueda explicar la relación de su módulo con el sistema completo.

Se revisaron los issues oficiales [#81](https://github.com/wichis/26b_is1_proyecto-final/issues/81), [#82](https://github.com/wichis/26b_is1_proyecto-final/issues/82), [#83](https://github.com/wichis/26b_is1_proyecto-final/issues/83) y [#84](https://github.com/wichis/26b_is1_proyecto-final/issues/84); el README, la plantilla actual de módulos y los archivos de develop; las clases 13–25 relacionadas con el proyecto; las memorias locales; y el estilo aplicado localmente al módulo Profesores.

| Etiqueta | Significado |
|---|---|
| **Requisito oficial** | Está escrito en un issue vigente del repositorio. |
| **Indicación de clase** | Resume una explicación docente sobre el proyecto. |
| **Propuesta de equipo** | Sirve para coordinar, pero requiere acuerdo del grupo. |
| **Pendiente** | Las fuentes disponibles no fijan una decisión única. |

Las instrucciones más recientes de los issues rigen la organización, las extensiones y la integración. Las clases explican el propósito del análisis y los modelos. Las memorias y pautas locales son antecedentes de trabajo, no instrucciones oficiales.

## 1. Estructura común

**Requisito oficial:** el issue #82 concentra el trabajo documental en docs/architecture/diagrams/, docs/modulos/ y README.md, y propone carpetas para tres niveles.

~~~text
README.md
docs/
├── architecture/
│   └── diagrams/
│       ├── nivel-0-contexto/
│       ├── nivel-1-modulos/
│       └── nivel-2-especiales/
└── modulos/
    ├── m1_alumnos.md
    ├── m2_inscripciones.md
    ├── m3_profesores.md
    └── ...
~~~

| Ubicación | Contenido |
|---|---|
| README.md | Información general del sistema y navegación de nivel 0. |
| docs/modulos/ | Documento principal de cada módulo basado en la plantilla oficial. |
| nivel-0-contexto/ | Vistas integradas del sistema completo. |
| nivel-1-modulos/ | Diagramas de módulos individuales. |
| nivel-2-especiales/ | Diagramas que no corresponden a una vista de nivel 0 ni a un módulo aislado. La clasificación de ER y del modelo general de clases aquí es una propuesta pendiente de confirmar. |

El issue #82 fija las carpetas, pero no especifica todos los tipos de diagrama que deben quedar en nivel-2-especiales. La ubicación de los modelos ER y de clases generales se propone aquí para revisión.

## 2. README general y documentos de módulo

**Requisito oficial:** el issue #81 limita el README raíz a información de nivel 0, pide completar sus secciones y no permite diagramas específicos de un solo equipo.

El README raíz debe explicar el sistema de control escolar como un todo. Se proponen estas secciones generales:

- Introducción y contexto.
- Problemas y oportunidades que atiende el sistema.
- Alcance, límites y exclusiones generales.
- Requerimientos funcionales y no funcionales de nivel 0.
- Diagramas generales de nivel 0.
- Tabla general de roles y permisos por módulo.
- Índice de módulos que sirva como navegación.
- Abreviaturas y nomenclatura compartidas.

El índice debe conducir a los documentos de módulo sin convertir el README en una suma de descripciones o diagramas particulares. Confirmar con la persona responsable cómo interpretar el índice bajo la indicación de “solo nivel 0”.

Cada documento de módulo debe quedar en docs/modulos/ y conservar la organización de la plantilla oficial: resumen; objetivo y alcance; requerimientos funcionales; actores; diagramas; glosario y abreviaturas; requerimientos no funcionales. Si hacen falta fichas complementarias, el documento principal debe enlazarlas.

La plantilla actual vive en modulos/m0-NOMBRE_MODULO.template.md. Al reorganizar, debe moverse o copiarse a docs/modulos/ y reconciliarse con las cantidades de diagramas más recientes.

## 3. Identificadores y nombres de módulo

**Propuesta de equipo:** reutilizar el orden en que #82 enumera los módulos y asignar identificadores M1–M9, sin ceros iniciales. La numeración todavía requiere acuerdo de los equipos.

| ID propuesto | Módulo | Nombre propuesto del archivo principal |
|---|---|---|
| M1 | Alumnos | m1_alumnos.md |
| M2 | Inscripciones | m2_inscripciones.md |
| M3 | Profesores | m3_profesores.md |
| M4 | Asignaturas | m4_asignaturas.md |
| M5 | Calendario de exámenes | m5_calendario_examenes.md |
| M6 | Aulas | m6_aulas.md |
| M7 | Calificaciones | m7_calificaciones.md |
| M8 | Catálogo de exámenes | m8_catalogo_examenes.md |
| M9 | Periodo | m9_periodo.md |

En títulos, requerimientos, tablas, enlaces y diagramas se debe conservar el mismo ID y nombre. Se propone usar minúsculas y guion bajo en archivos, sin espacios ni caracteres invisibles. Los rótulos visibles pueden conservar tildes.

La autenticación puede mantenerse como componente transversal llamado auth, sin asignarle M1–M9 hasta que el grupo acuerde su relación con Alumnos y los demás módulos.

## 4. Extensiones permitidas

**Requisito oficial:** el issue #83 autoriza únicamente .md, .png y .wsd.

- Los documentos se guardan en .md.
- Cada fuente PlantUML se guarda en .wsd.
- Cada diagrama también se entrega como imagen .png, con el mismo nombre base que su fuente.
- No usar .uml ni .puml en la entrega final.

El ejemplo de árbol del issue #82 conserva .uml, pero el issue #83 posterior fija las extensiones permitidas. Al renombrar, se conserva el nombre base de la fuente y se cambia la extensión a .wsd.

La fuente .wsd debe ser la versión editable de referencia. El Markdown enlaza la fuente e inserta la imagen renderizada. Se propone evitar duplicar el código completo del diagrama dentro del Markdown.

## 5. Nomenclatura y cantidad de diagramas

El issue #82 define prefijos por nivel, módulo y tipo de diagrama. Estos ejemplos adaptan las extensiones a la regla más reciente del issue #83.

| Tipo | Cantidad indicada por las fuentes | Ejemplo |
|---|---|---|
| DCU, casos de uso | Uno por módulo | n1-m3-profesores-dcu.wsd y n1-m3-profesores-dcu.png |
| DAC, actividades | Uno por caso de uso | n1-m3-profesores-dac-cu01.wsd y n1-m3-profesores-dac-cu01.png |
| DSE, secuencia | Uno por caso de uso | n1-m3-profesores-dse-cu01.wsd y n1-m3-profesores-dse-cu01.png |
| DCO, componentes | Uno por módulo, según el árbol de #82 y la aclaración del 25 de noviembre | n1-m3-profesores-dco.wsd y n1-m3-profesores-dco.png |
| DCL, clases | Uno por módulo en #82; la clase 24 también explica la integración de una vista general | n1-m3-profesores-dcl.wsd y n1-m3-profesores-dcl.png |
| DES, tipo ejemplificado como des-<concepto> | El ejemplo de #82 indica al menos uno; confirmar expansión y alcance | n1-m3-profesores-des-perfil-docente.wsd y n1-m3-profesores-des-perfil-docente.png |

Se conserva DES como aparece en el ejemplo. No se propone expandir la sigla hasta confirmar qué representa exactamente.

Hay una contradicción que se debe corregir al actualizar la plantilla: modulos/m0-NOMBRE_MODULO.template.md indica un DCO por caso de uso, mientras el árbol de #82 indica un DCO por módulo. La interpretación de trabajo de esta guía es un DCO por módulo, respaldada por el issue más reciente y por la aclaración de equipo del 25 de noviembre. La plantilla debe actualizarse antes de que los equipos la usen como referencia.

La clase 24 distingue los diagramas de clases de cada módulo de una vista de clases integrada del sistema. Se propone mantener esa vista fuera del README raíz y clasificarla en nivel-2-especiales; falta confirmar el nombre y la ubicación con quien consolide la arquitectura.

## 6. Formato de Markdown

**Requisito oficial:** el issue #84 solicita homogeneidad en diagramas y archivos Markdown, presentación avanzada y referencias funcionales.

**Indicación de clase:** la clase 23 pide homogeneidad en títulos, énfasis, código, imágenes y estructura. La clase 24 pide homologar los nombres de actores y conceptos entre requisitos y diagramas.

- Un título principal por archivo y encabezados en orden.
- Redacción clara, con una idea por párrafo.
- Tablas para datos comparables y listas para pasos o enumeraciones.
- Explicar las siglas al primer uso y mantener una sola forma de nombrar actores, módulos, casos de uso y entidades.
- Incluir texto alternativo para cada imagen y una descripción breve cuando haga falta contexto.
- Usar rutas relativas dentro del repositorio.
- Mostrar el enlace a la fuente .wsd y la imagen .png del mismo diagrama.

Ejemplo desde docs/modulos/m3_profesores.md:

~~~markdown
### Diagrama de casos de uso

Fuente: [n1-m3-profesores-dcu.wsd](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dcu.wsd)

![Diagrama de casos de uso del módulo Profesores](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dcu.png)

El diagrama presenta los actores y objetivos que atienden dentro del módulo.
~~~

## 7. Estilo visual común de PlantUML

**Requisito oficial:** el issue #84 rechaza el formato gris predeterminado y pide homologar colores, componentes y conceptos. La paleta azul clara con acentos amarillos se tomó de la propuesta local de M3 Profesores; falta acordarla como estándar de todos los equipos.

| Uso | Color |
|---|---|
| Fondo | #FFFFFF |
| Relleno principal | #DCEEFF |
| Relleno secundario | #F7FBFF |
| Acento | #FFF2CC |
| Borde y flechas | #355C7D |
| Borde de acento | #B58A1C |
| Texto | #243B53 |
| Líneas secundarias | #8BA7C2 |

Bloque inicial propuesto para reutilizar y adaptar a cada tipo de diagrama:

~~~plantuml
@startuml
skinparam defaultFontName Arial
skinparam defaultFontSize 15
skinparam shadowing false
skinparam backgroundColor #FFFFFF
skinparam dpi 150
skinparam roundcorner 8
skinparam ArrowColor #355C7D
skinparam BorderColor #355C7D
skinparam FontColor #243B53
skinparam actor {
  BackgroundColor #FFF2CC
  BorderColor #B58A1C
  FontColor #243B53
}
skinparam usecase {
  BackgroundColor #DCEEFF
  BorderColor #355C7D
  FontColor #243B53
}
skinparam sequence {
  ParticipantBackgroundColor #DCEEFF
  ParticipantBorderColor #355C7D
  LifeLineBorderColor #8BA7C2
  ActorBorderColor #B58A1C
  GroupBackgroundColor #FFF7D6
  GroupHeaderFontColor #243B53
}
skinparam activity {
  BackgroundColor #DCEEFF
  BorderColor #355C7D
  DiamondBackgroundColor #FFF2CC
  DiamondBorderColor #B58A1C
}
skinparam state {
  BackgroundColor #DCEEFF
  BorderColor #355C7D
}
skinparam class {
  BackgroundColor #DCEEFF
  BorderColor #355C7D
  FontColor #243B53
}
skinparam component {
  BackgroundColor #DCEEFF
  BorderColor #355C7D
  FontColor #243B53
}
skinparam package {
  BackgroundColor #F7FBFF
  BorderColor #8BA7C2
  FontColor #243B53
}
~~~

Usar la paleta con moderación. Si un diagrama necesita otro elemento PlantUML, asignarle colores de la misma familia. La claridad y la lectura a tamaño de presentación tienen prioridad sobre decorar el diagrama.

## 8. Enlaces, imágenes y calidad del archivo

El issue #84 pide revisar las referencias. Antes de integrar:

- Abrir el documento en GitHub y comprobar que cada enlace e imagen se muestre.
- Confirmar que cada fuente .wsd tenga su .png y que ambos compartan el nombre base.
- Verificar mayúsculas, minúsculas, espacios y extensión exacta de cada ruta.
- Guardar los textos como UTF-8 y revisar tildes y símbolos.
- Confirmar que actores y conceptos coincidan en el Markdown, los requisitos y los diagramas relacionados.
- Comprobar que la entrega use únicamente las extensiones autorizadas por el issue #83.

## 9. Coordinación de equipos

**Requisito oficial:** el issue #83 indica integrar directamente en develop, sin necesidad de PR, y deja la responsabilidad de no corromper el proyecto en los equipos.

**Propuesta operativa de equipo:** actualizar develop antes de empezar y antes de integrar; trabajar principalmente en el módulo propio; coordinar los cambios al README con una persona responsable; y usar la cuenta personal de GitHub para que quede registrada la contribución de cada integrante. Estos acuerdos no asignan automáticamente a una persona como responsable del README.

Cuando una decisión compartida cambie un actor, dato, permiso o término, revisar los módulos afectados y sus diagramas antes de integrar.

## 10. Lista de revisión

- [ ] Los documentos de módulo están en docs/modulos/ y siguen la plantilla reconciliada.
- [ ] Los diagramas están en la carpeta correspondiente a nivel 0, 1 o 2.
- [ ] Solo se usaron .md, .png y .wsd en los archivos de la entrega.
- [ ] Cada .wsd tiene su imagen .png con el mismo nombre base.
- [ ] Los nombres de módulos, actores, casos de uso y conceptos coinciden en todo el proyecto.
- [ ] Los diagramas usan el estilo acordado y no conservan el gris predeterminado.
- [ ] El README contiene información integrada de nivel 0 y no diagramas de un solo equipo.
- [ ] Los enlaces se abren y las imágenes se ven en GitHub.
- [ ] Se revisaron la codificación, ortografía, tildes y legibilidad.
- [ ] No se integraron cambios ajenos al módulo o a la tarea.

## 11. Diagnóstico de develop consultado

En el árbol de develop del commit 38c99499 se encontraron 248 archivos: 20 Markdown, 146 PNG, 46 UML, 34 PUML, un archivo sin extensión y un nombre PNG con un carácter invisible al final. No había archivos WSD. La suma de fuentes UML fue 80, dos menos que los 82 reportados en el mensaje de revisión del grupo; conviene volver a contar antes de hacer renombres masivos.

También se observó que docs/architecture/diagrams/ sigue plano, no existe docs/modulos/, y los documentos de módulo están bajo modulos/. Los nombres actuales incluyen m8_Aulas.md y m8_calificaciones.md, además de m02_periodo.md y modulo-inscripciones.md. El README raíz incluye diagramas específicos del equipo 6 y su índice solo enlaza M1, M2 y M4.

La carpeta de diagramas contiene nombres mezclados. Por ejemplo, su README enlaza Diagrama_De_Herencia.png, mientras el árbol contiene Diagrama _De_Herencia.png con un espacio adicional. Es un ejemplo concreto de por qué se debe validar el destino real de cada referencia.

## 12. Decisiones por cerrar antes de declararlo estándar

| Tema | Estado |
|---|---|
| Numeración M1–M9 según el orden de #82 | Propuesta; requiere acuerdo y actualización coordinada de nombres y enlaces. |
| Paleta azul clara y amarilla | Propuesta probada localmente en M3; requiere acuerdo común. |
| Ubicación del modelo ER y de clases integrado | Propuesta para nivel-2-especiales; confirmar con quien consolide la arquitectura. |
| Significado y cantidad de diagramas DES | #82 muestra al menos uno, pero falta confirmar qué representa DES. |
| Cantidad de DCO en la plantilla | #82 indica uno por módulo; la plantilla vigente dice uno por caso de uso. Actualizarla para eliminar el conflicto. |
| Responsable del README y de la consolidación general | Pendiente de asignación por el grupo. |
| Ubicación oficial de esta guía | Se propone docs/architecture/diagrams/FORMATO_UNIVERSAL.md; confirmar con la persona responsable. |

## Fuentes consultadas

### Issues y archivos oficiales

- [Issue #81: README](https://github.com/wichis/26b_is1_proyecto-final/issues/81).
- [Issue #82: orden y estructura](https://github.com/wichis/26b_is1_proyecto-final/issues/82).
- [Issue #83: entrega, develop y extensiones](https://github.com/wichis/26b_is1_proyecto-final/issues/83).
- [Issue #84: formato de diagramas y Markdown](https://github.com/wichis/26b_is1_proyecto-final/issues/84).
- [README actual de develop](https://github.com/wichis/26b_is1_proyecto-final/blob/develop/README.md).
- [Plantilla actual de módulo](https://github.com/wichis/26b_is1_proyecto-final/blob/develop/modulos/m0-NOMBRE_MODULO.template.md).
- [Módulo Profesores en develop](https://github.com/wichis/26b_is1_proyecto-final/blob/develop/modulos/m3_profesores.md).
- [README actual de diagramas](https://github.com/wichis/26b_is1_proyecto-final/blob/develop/docs/architecture/diagrams/README.md).

### Clases relacionadas

- Clase 13, 2 de octubre: el sistema final debe ser homogéneo; los integrantes deben conocer el sistema completo y sus interacciones.
- Clase 14, 7 de octubre: coordinar commits e integraciones y entregar cambios sin errores.
- Clases 17–19, 21–30 de octubre: propósito y uso de diagramas de contexto, casos de uso, componentes, clases, secuencia y actividades.
- Clase 21, 11 de noviembre: niveles de lo general a lo particular y profundidad máxima de nivel 2.
- Clase 22, 13 de noviembre: documentar datos, metadatos, condiciones y reglas por módulo; considerar autorizaciones y permisos.
- Clase 23, 18 de noviembre: homogeneidad de títulos, énfasis, código, imágenes y estructura Markdown.
- Clase 24, 25 de noviembre: homologar términos entre casos de uso y diagramas; integrar aportaciones en una vista completa del sistema.
- Clase 25, 27 de noviembre: presentar el documento de GitHub, cuidar la calidad de los archivos de texto y asumir responsabilidad colectiva al integrar.

Las pautas y el plan locales se revisaron como antecedentes. Algunas instrucciones suyas, como el flujo de PR y la fecha del 20 de noviembre, ya no corresponden a la entrega vigente del issue #83.
