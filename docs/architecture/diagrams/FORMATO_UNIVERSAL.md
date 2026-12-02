# Formato universal

**Aplicación:** estándar de trabajo para los seis equipos en el `develop` del clon.  
**Corte revisado:** 30 de noviembre de 2026, rama develop, commit 38c99499b498fc1f067bfe489e6d628b3cbe34b7.  
**Ubicación:** `docs/architecture/diagrams/FORMATO_UNIVERSAL.md`.

## Propósito y fuentes

Este formato establece cómo organizar, nombrar, presentar y revisar los documentos y diagramas de todos los módulos. La meta es que el repositorio se lea como un sistema integrado y que cada equipo pueda explicar la relación de su módulo con el sistema completo.

Se consultaron los issues oficiales [#81](https://github.com/wichis/26b_is1_proyecto-final/issues/81), [#82](https://github.com/wichis/26b_is1_proyecto-final/issues/82), [#83](https://github.com/wichis/26b_is1_proyecto-final/issues/83) y [#84](https://github.com/wichis/26b_is1_proyecto-final/issues/84). También se revisaron el README, la plantilla de módulos, los archivos de `develop`, las notas del proyecto y el estilo aplicado al módulo Profesores.

| Etiqueta | Significado |
|---|---|
| **Requisito oficial** | Está escrito en un issue vigente del repositorio. |
| **Estándar del grupo** | Criterio de trabajo que se aplica en el clon. |
| **Pendiente** | Las fuentes disponibles no fijan una decisión única. |

Las instrucciones más recientes de los issues rigen la organización, las extensiones y la integración. Los criterios específicos del grupo complementan los lineamientos oficiales en el clon.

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
| nivel-2-especiales/ | Diagramas que no corresponden a una vista de nivel 0 ni a un módulo aislado. Incluye el modelo entidad-relación y el diagrama de clases integrado del sistema. |

## 2. README general y documentos de módulo

**Requisito oficial:** el issue #81 limita el README raíz a información de nivel 0, pide completar sus secciones y no permite diagramas específicos de un solo equipo.

Para futuras ediciones del README raíz, organiza la información del sistema de control escolar en los siguientes apartados.

- Introducción y contexto.
- Problemas y oportunidades que atiende el sistema.
- Alcance, límites y exclusiones generales.
- Requerimientos funcionales y no funcionales de nivel 0.
- Diagramas generales de nivel 0.
- Tabla general de roles y permisos por módulo.
- Índice de módulos que sirva como navegación.
- Abreviaturas y nomenclatura compartidas.

El índice enlaza los documentos de los módulos. Sus descripciones y diagramas particulares se desarrollan en la documentación de cada módulo.

Cada documento de módulo debe quedar en docs/modulos/ y conservar la organización de la plantilla oficial: resumen; objetivo y alcance; requerimientos funcionales; actores; diagramas; glosario y abreviaturas; requerimientos no funcionales. Si hacen falta fichas complementarias, el documento principal debe enlazarlas. En cada módulo se recomienda documentar el dato principal, sus metadatos y las reglas aplicables, incluidos los permisos cuando correspondan.

La plantilla actual vive en modulos/m0-NOMBRE_MODULO.template.md. Al reorganizar, debe moverse o copiarse a docs/modulos/ y reconciliarse con las cantidades de diagramas más recientes.

## 3. Identificadores y nombres de módulo

**Estándar del grupo.** Usar los identificadores M1–M9, sin ceros iniciales, según el orden de los módulos en el issue #82. Al migrar archivos existentes, actualizar en el mismo cambio las rutas y referencias afectadas.

| ID | Módulo | Nombre del archivo principal |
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

En títulos, requerimientos, tablas, enlaces y diagramas se debe conservar el mismo ID y nombre. Usar minúsculas y guion bajo en los archivos principales de módulo, sin espacios ni caracteres invisibles. Los rótulos visibles pueden conservar tildes.

Documentar la autenticación como componente transversal `auth`. Su relación con Alumnos y los demás módulos se detalla en la documentación correspondiente.

## 4. Extensiones permitidas

**Requisito oficial:** el issue #83 autoriza únicamente .md, .png y .wsd.

- Los documentos se guardan en .md.
- Cada fuente PlantUML se guarda en .wsd.
- Cada diagrama también se entrega como imagen .png, con el mismo nombre base que su fuente.
- No usar .uml ni .puml en la entrega final.

El ejemplo de árbol del issue #82 conserva .uml, pero el issue #83 posterior fija las extensiones permitidas. Al renombrar, se conserva el nombre base de la fuente y se cambia la extensión a .wsd.

La fuente .wsd debe ser la versión editable de referencia. El Markdown enlaza la fuente e inserta la imagen renderizada. Mantener el código completo del diagrama en el archivo fuente.

## 5. Nomenclatura y cantidad de diagramas

El issue #82 define prefijos por nivel, módulo y tipo de diagrama. Estos ejemplos adaptan las extensiones a la regla más reciente del issue #83.

| Tipo | Cantidad indicada por las fuentes | Ejemplo |
|---|---|---|
| DCU, casos de uso | Uno por módulo | n1-m3-profesores-dcu.wsd y n1-m3-profesores-dcu.png |
| DAC, actividades | Uno por caso de uso | n1-m3-profesores-dac-cu01.wsd y n1-m3-profesores-dac-cu01.png |
| DSE, secuencia | Uno por caso de uso | n1-m3-profesores-dse-cu01.wsd y n1-m3-profesores-dse-cu01.png |
| DCO, componentes | Uno por módulo, según el árbol de #82 | n1-m3-profesores-dco.wsd y n1-m3-profesores-dco.png |
| DCL, clases | Uno por módulo, según el árbol de #82 | n1-m3-profesores-dcl.wsd y n1-m3-profesores-dcl.png |
| DES, tipo ejemplificado como des-<concepto> | El ejemplo de #82 indica al menos uno; confirmar expansión y alcance | n1-m3-profesores-des-perfil-docente.wsd y n1-m3-profesores-des-perfil-docente.png |

Conservar la sigla DES del ejemplo de #82. Su significado y alcance están por confirmar.

Entregar un DCO por módulo, siguiendo el árbol de #82. La plantilla `modulos/m0-NOMBRE_MODULO.template.md` aún indica uno por caso de uso. Aplicar este formato para la cantidad de DCO hasta que se actualice la plantilla.

Además de los diagramas de clases por módulo, incluir una vista integrada del sistema en `nivel-2-especiales` para mostrar las relaciones entre módulos.

## 6. Formato de Markdown

**Requisito oficial:** el issue #84 solicita homogeneidad en diagramas y archivos Markdown, presentación avanzada y referencias funcionales.

Mantener criterios comunes de títulos, énfasis, código, imágenes y estructura. Usar los mismos nombres para actores y conceptos en requisitos, casos de uso y diagramas.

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

**Requisito oficial:** el issue #84 rechaza el formato gris predeterminado y pide homologar colores, componentes y conceptos. El estándar del grupo usa una paleta azul clara con acentos amarillos para todos los módulos.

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

Usar este bloque como base y adaptarlo a cada tipo de diagrama.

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

**Estándar del grupo.** Actualizar `develop` antes de empezar y antes de integrar. Trabajar en los módulos del encargo, coordinar los cambios al README con los equipos afectados y usar cuentas personales de GitHub para registrar cada contribución.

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

## 12. Pendientes de aplicación

| Tema | Pendiente |
|---|---|
| Migración de archivos existentes | Aplicar los IDs, las rutas y los nombres en los módulos que se actualicen. Verificar sus enlaces y referencias cruzadas. |
| Diagramas DES | Confirmar con el docente el significado, el alcance y la cantidad esperada. |
| Plantilla de módulo | Actualizar la cantidad de DCO a uno por módulo, conforme a #82. |
| Coordinación del README y de la consolidación general | Definir con el grupo quién coordina esos cambios. |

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
