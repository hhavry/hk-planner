# HK Planner Hotel Monserrat — contexto del proyecto

Archivo de contexto para quien retome esta app (una persona o un asistente de IA). Leelo antes de tocar `index.html`.

## Qué es

App web de estudio de Housekeeping para alumnos de primer año de la materia **Departamento de Front Office y Housekeeping (2.6.106)**, turno noche, 2.º cuatrimestre 2026. La docente es Helena Havrylets.

Los alumnos la usan para estudiar las rutinas hoteleras según la bibliografía y como **modelo de referencia** de la app que ellos mismos construyen en clase con vibecoding (Antigravity, plan gratuito), una pestaña por clase del 22/10 al 12/11.

- Público: https://hk-planner.vercel.app
- Repositorio: https://github.com/hhavry/hk-planner (rama `main`)
- Copia en Claude (artifact privado de la docente): https://claude.ai/artifact/KW4jZGd44w7g9PBtbUBFhb

El «Hotel Monserrat» es **ficticio**: 24 habitaciones en 3 pisos (101–108, 201–208, 301–308) más áreas públicas.

## Cómo está hecha

- Un único archivo `index.html` con HTML, CSS y JavaScript adentro. Sin build, sin dependencias, sin backend.
- Única carga externa: Google Fonts (Bricolage Grotesque para títulos, Figtree para texto), con fuentes de respaldo.
- El avance de cada alumno se guarda en `localStorage`, clave `hkplanner.v1`, solo en su dispositivo. No hay nombres, cuentas ni seguimiento: fue una decisión de la docente.
- Todo el DOM se arma con la función `h(tag, attrs, ...hijos)`. El texto ingresado por el usuario se inserta siempre con `textContent`.
- Navegación por hash: `#departamento` (pantalla inicial), `#gestion`, `#operaciones`, `#ropa`, `#areas`, `#repaso`. Los hashes viejos redirigen (`OLD`): `#rutina` → operaciones, `#gobernanta` → gestion, `#fondo` y `#control` → ropa, `#frecuencias` → areas.
- Debe verse bien en celular (400 px) y no tener scroll horizontal de página. Solo tablas y el calendario se deslizan dentro de su propio contenedor.

### Publicar un cambio

1. Editar `index.html`.
2. Probarlo abriéndolo en el navegador (y a 400 px de ancho).
3. Commit y push a `main`. Vercel publica solo en el mismo link en un minuto.

El artifact de Claude es el mismo contenido sin `<!DOCTYPE>`, `<html>`, `<head>` ni `<body>` (Claude los agrega al publicar). Si se actualiza uno, actualizar el otro.

## Estructura de la app

Desde el 2/11/2026 la app es un **reflejo de las presentaciones de clase**: una pestaña por unidad o parte, y cada sección abre con su número y su portada, como en las diapositivas. Seis pestañas (en celular, dos filas de tres):

| Pestaña (`id`) | Contenido | Funciones y datos |
| --- | --- | --- |
| El departamento (`departamento`) | Unidad 5, § 5.1 a 5.10: concepto, funciones y objetivos, organigramas, Cuarto de Blancos, cinco áreas, Room Manager, Ama de Llaves (tiempo, pirámide invertida, profesiograma, llaves maestras), departamentos, relación con Recepción y Reservas (listado de primera hora, cambio de habitación, cruce de cierre con casillas), otros departamentos, ergonomía, imagen profesional, experiencia del huésped. | `vU5`, `U5`, `RUT.cierre` |
| Gestión de pisos (`gestion`) | Unidad 6 (I), § 6.1 a 6.10. | `vU1`, `U1`, `CODES`, `NOMEN` |
| Personal y operaciones (`operaciones`) | Unidad 6 (II), § 6.11 a 6.19, con los procedimientos tildables de `RUT` y el parte de avería. | `vU2`, `U2`, `RUT`, `PROD`, `CMP`, `SYS` |
| Ropa y lavandería (`ropa`) | Unidad 6 (III), § 6.20 a 6.30: ropa, par stock (con calculadora), fibras, Cuarto de Blancos, suministros, lavandería (con la fórmula de capacidad), lavado y manchas, secado, ropa del huésped y tintorería, lencería, limpieza profunda, control de calidad e inventario (con calculadora), FO–HK. | `vU3`, `U3`, `calc`, `STOCK_SVG` |
| Áreas públicas (`areas`) | Unidad 7, § 7.1 a 7.3, y su síntesis. | `vU7`, `U7` |
| Repaso (`repaso`) | Preguntas de repaso filtrables por unidad o sección (con «Todas las unidades», 25 al azar por vuelta), práctica de códigos y «Ordená los pasos» (ocupada, salida, turn down, baño, cama, recorrido de la ropa, lavado de ropa muy sucia, ropa del huésped, rutina de la brigada). | `vRep`, `QUIZ`, `PARTS`, `SECS`, `orderGame` |

Componentes de las unidades nuevas: `flow` (pasos con flechas), `org` (organigrama), `hbars` (barras horizontales), `stackRow` (barra apilada), `calc` (calculadora con campos numéricos), `sheet` (planilla de ejemplo), `checks` (casillas guardadas), `amp()` (marca «Diapositiva violeta»), `POST_SVG` (figuras de postura de 5.8).

Las preguntas de repaso están en `QUIZ`: las de la Unidad 6 (I y II) y, desde el 27/11/2026, 73 más de las Unidades 5, 6 (III) y 7, redactadas a partir del documento de la cátedra «Preguntas de repaso HK – Unidades 5 a 7». Cada pregunta lleva `s` (la sección); la unidad se deduce de la sección.

En `RUT`, cada paso es `[paso, porqué, subpasos, alTerminar]`; del segundo en adelante son opcionales. Los subpasos se numeran solos (1.1, 1.2…). Una rutina puede tener además `note`, `losNo`, `boxes` y `warn`. El avance tildado se guarda por rutina y cantidad de pasos (`S.done["ocupada@10"]`), para que un cambio de pasos no herede tildes viejas.

## De dónde sale el contenido

Fuentes, en este orden de prioridad (para las Unidades 5, 6 (III) y 7, las presentaciones de clase «1 PPT HK unidad 5 completa», «6 PPT HK - Unidad 6.20-6.24», «7 PPT HK Unidad 6.25-6.30» y «8 PPT HK Unidad 7»):

1. **La presentación de clase de la Unidad 6, parte II** (Clase 13, «El personal de limpieza y los procesos de operaciones», § 6.11 a 6.20), que la docente enseña desde el 29/10/2026. La pestaña Rutina tiene que ser fiel a ella: procedimientos, nombres, ejemplos y actualizaciones salen de ahí. A su vez sigue a Simón (pp. 51-64 y 81-83), a Olmo Garre (Caps. 2 y 7) y a FEHGRA (2012), *Manual de procedimientos para mucamas*.
2. El **Cuadernillo 2 – Housekeeping 2026** de la cátedra, **revisión de octubre de 2026**, para todo lo que la presentación no cubre: Unidad 5 (Housekeeping–Mantenimiento), § 5.3 (nombres de los puestos), § 6.6, 6.9, 6.29, 6.30 y 7.1 a 7.3.

Cambios del 29/10/2026 para alinear la app con la presentación:

- La habitación de salida dejó de ser la rutina de 15 pasos del cuadernillo: ahora son los 8 pasos de FEHGRA (pp. 60-64), y la ocupada es el procedimiento base de 10 pasos.
- El baño dejó de ser la secuencia de 8 pasos de Simón: ahora son los 7 de FEHGRA (cerámicos, sanitarios, accesorios, puertas y espejos, grifería, piso, examinar). Amenities y toallas se reponen en el paso 8 de la habitación. La pregunta «¿por qué el inodoro es lo último?» se reemplazó por «¿por qué cepillo y paño exclusivos?».
- El armado de cama son las 6 capas de la diapositiva de § 6.16. Las fundas van con la abertura hacia el centro de la cama (Simón); «pie de cama» en FEHGRA es la alfombrita descartable del turn down.
- Los productos básicos son ocho, no siete; paños: «Muebles y superficies» y «Vasos y vidrios», con los colores de la diapositiva 15 (rojo `#c0473a`, ámbar `#d9a43a`, azul `#4d7ea8`, coral `#d9785e`; en modo oscuro, versiones más claras). Pedido de la docente: la presentación ya está publicada con esos colores.
- Donde FEHGRA dice «Supervisor», la app dice «el supervisor (la gobernanta)», como la clase.
- A pedido de la docente, la salida suma subpasos de clase que FEHGRA no trae: vajilla de Room Service al pasillo, del cesto solo los papeles de adentro, retirar incluso las toallas que parecen sin usar, contar la ropa blanca y revisar daños (paso 3); aspirar desde el fondo hacia la puerta (paso 4); rociar el baño y dejar actuar mientras se arma la cama (paso 5); aromatizar, cerrar, reporte de piso con hora de entrada y salida y volver al office (paso 8).

Diferencias dentro de la propia presentación, **pendientes de que la docente las corrija** (la app sigue el contenido de las diapositivas, no las portadas ni el cierre):

- Diapositiva 32 (portada de 6.14): todavía dice «Pasos 1 a 5 · 6 a 10 · 11 a 15», de la rutina vieja de 15 pasos.
- Diapositiva 11 (portada de 6.12): dice «Los siete productos»; la diapositiva 16 dice ocho.
- Diapositiva 78 (síntesis): «El inodoro, al final y con su paño». En la secuencia de FEHGRA (diapositiva 60) los sanitarios son el paso 2.
- Diapositiva 18: en la tabla, secuestrante es 6 y limpiador de pisos 7; en las notas del orador están al revés.

Regla de trabajo: **no inventar contenido hotelero**. Si algo no está en el cuadernillo, se marca en la app como «Práctica del sector» o «Modelo de ejemplo», o se consulta a la docente.

Cosas que **no** vienen del cuadernillo y están marcadas o pendientes de confirmar con la docente:

- Varios «Por qué» de armado de cama y de habitación no rentada.
- Las 46 preguntas de repaso (redactadas a partir del cuadernillo, del manual de FEHGRA y de la presentación de la Unidad 6 (II), sin contrastar con parciales).
- Los días de la semana del calendario quincenal (el cuadernillo fija la frecuencia, no el día).
- El formato y los datos de las tres planillas tipo.
- La interpretación de la rotación de colchones: «giro de 180°» = dar vuelta de cara; «cambio cabeza-pies» = girar sobre la cama. **Pendiente de confirmación.**
- El aviso sobre colchones de una sola cara y sus ejemplos.
- Tres prácticas ambientales marcadas «Práctica del sector».
- En la pestaña Hoy: la distribución de las tareas de cada puesto a lo largo del turno (las tareas salen del cuadernillo, el orden y agrupación no) y las cinco tareas de ejemplo de «Mi casa».

El calendario quincenal y la pestaña Hoy comparten el mismo criterio de días: `calIdx(fecha)` devuelve la posición 0–13 dentro de un ciclo de dos semanas que empieza un lunes.

## Preferencias de la docente (respetarlas)

- Idioma: español rioplatense, con voseo («tocá», «elegí»).
- El recuadro de prohibiciones se titula **«Los No»** y cada ítem empieza con «Nunca…» o «Jamás…».
- La práctica se llama **«Preguntas de repaso»**, no «tipo parcial».
- **Gobernanta vs. Ama de Llaves (criterio del cuadernillo, revisión de octubre de 2026):** Ama de Llaves es la cabeza del departamento; gobernanta es la supervisora de pisos. La mucama **retira** el reporte, la llave de piso y las novedades en la oficina del Ama de Llaves (el reporte lo confecciona la gobernanta) y al terminar el turno los **entrega a la gobernanta**, a quien también reporta las habitaciones con No molestar, las averías y los objetos olvidados. Donde esto se aparta de Simón, el cuadernillo aclara «(en Simón: Ama de Llaves)».
- Las pestañas llevan **iconos de línea de un solo tono** (cama, calendario, reloj, planilla). No usar rectángulos de colores ahí: se confunden con el código de paños.
- Paleta tomada de las diapositivas de la cátedra: fondo crema `#f5f3ee`, marrón oscuro `#2a1b18` para texto y bandas de sección, terracota `#a44e33` como acento. En modo oscuro, fondo marrón y acento durazno `#e89d7f`.
- Alto contraste y secciones bien separadas: cada título de sección (`h3`) es una banda oscura de ancho completo.
- Los colores con significado no se tocan: paños, verde/rojo de respuesta, resaltado semanal y quincenal del calendario.
- Quiere visibilidad: tareas a la vista, modelos que se abren con un clic, imágenes cuando ayudan.

## Proyecto de clase relacionado

El diseño del proyecto de vibecoding de los alumnos (cronograma, 17 reglas, prompts por clase, rúbrica, uso de Antigravity gratuito) está en un documento aparte de Claude: «HK Planner: proyecto de vibecoding para Housekeeping». La docente quiere que, además de la materia, los alumnos vean para qué sirve el vibecoding y puedan usar la app en su casa: por eso la pestaña Hoy incluye «Mi casa».

## Criterio para las Unidades 5, 6 (III) y 7 (27/11/2026)

- A pedido de la docente, quedan afuera las **notas de actualización** y las diapositivas **«Hotelería hoy»**, igual que en la Unidad 6 (I y II).
- Las diapositivas de fondo violeta (tintorería en 6.26, limpieza profunda en 6.28 y la comparación gobernanta–limpiadora–valet en 7.1) se muestran con la marca «Diapositiva violeta · No entra en las preguntas de repaso» y no generan preguntas, como en el documento de preguntas de la cátedra. «Ampliación» no se usa como marca propia: en las diapositivas es la etiqueta del organigrama completo de Simón (5.3), y así aparece.
- 28/11/2026: Unidades 5 y 7 cotejadas diapositiva por diapositiva. Los subtítulos (`h4`) llevan el título de cada diapositiva, las portadas (`secHead`) repiten la lista de temas de la diapositiva de portada (5.8 y 5.9 no tienen lista) y la referencia bajo el título de cada unidad es la de su portada.
- Decisiones de la docente (28/11/2026), que se apartan de la diapositiva de la Unidad 5:
  - Sigla RS: vale «Rechazó el servicio» (Refused service), como en 6.2. En la tabla de terminología de 5.6 se reemplazó «Room status».
  - Gran maestra: vale 6.10 («no abre si el huésped puso el seguro»; la que abre igual es la de emergencia). En 5.4 se reemplazó «abre incluso con doble vuelta».
