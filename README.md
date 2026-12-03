# InorgánicIA

Química General e Inorgánica (1159, Grado en Farmacia, UMH): práctica adaptativa con ejercicios generados y corregidos por código. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/inorganicia/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24786551.svg)](https://doi.org/10.5281/zenodo.24786551)

**Idiomas:** español (por defecto), inglés y portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL). Con `?ejemplo` se abre directamente un estudiante de demostración.

## Novedades de la versión 1.1: más visual, con evidencia detrás

- **Moléculas, redes y complejos en 3D** con un visor propio (sin librerías, funciona sin conexión): se giran con el ratón, el dedo o las flechas del teclado; los pares libres se ven como lóbulos. Aparecen después de responder (para no regalar la respuesta) y en el laboratorio.
- **Simulaciones animadas**: llenado de orbitales electrón a electrón (Madelung y Hund, con las excepciones), valoración de la dureza con EDTA en formato *predice-observa-explica* (curva de pCa y viraje del negro de eriocromo T), ensayo a la llama con espectro de líneas y desintegración aleatoria de 100 núcleos frente a la curva.
- **Gamificación moderada**: mapa de dominio por RA con bronce, plata y oro (40/70/90 %), reto diario de 5 ejercicios intercalados, racha de días y 13 logros ligados al dominio y al hábito. Sin rankings públicos ni puntos por rapidez.
- **Seguridad antes de comprobar** («Lo adivino / Creo que sí / Seguro») con gráfico de calibración y aviso de hipercorrección cuando se falla estando seguro.
- **Autoexplicación tras un fallo**: el estudiante marca en qué paso de la resolución falló.
- **Bloques de carga** para formular (dos filas de igual longitud = carga total cero) y un color por RA en toda la app.
- Informe de evidencia que justifica cada cambio (y lo que se descartó): ver la sección «Método y evidencia» de la app.

## Qué hace

- **Diagnóstico inicial**: 9 preguntas, una por cada resultado de aprendizaje (RA) de la guía docente.
- **Práctica adaptativa** con 25 generadores de ejercicios que cubren los 9 RA: formulación y nomenclatura IUPAC 2005 (binarios, hidróxidos, oxoácidos, oxisales, sales ácidas; en ambos sentidos), configuración electrónica (con excepciones e iones), electrones desapareados, números cuánticos, desintegración radiactiva y período de semidesintegración, electronegatividad, energía de ionización (con sus excepciones), radios atómicos e iónicos, posición en la tabla, TRPECV (geometría, hibridación, polaridad), orbitales moleculares, energía reticular, tipo de enlace, tipo de sólido, fuerzas intermoleculares, celda unidad y densidad, química descriptiva y aplicaciones biosanitarias, complejos (estado de oxidación, número de coordinación, dⁿ, nombre), material y seguridad de laboratorio, ajuste de ecuaciones, estequiometría y cálculos de las prácticas (dureza con EDTA, Lambert-Beer, emisión a la llama, recristalización del sulfato de cobre).
- **Corrección inmediata y explicada**: la solución la calcula el código; además se diagnostican errores típicos (subíndices intercambiados, paréntesis olvidados, estado de oxidación equivocado, geometría electrónica en lugar de molecular, factor 1000 en unidades, desintegración tratada como lineal, ligandos bidentados mal contados…).
- **Ruta adaptativa explicable**: modelo tipo Elo por tipo de ejercicio con olvido; nivel de dificultad elegido para una probabilidad de acierto ≥ 60 %; práctica intercalada y repaso espaciado. El estudiante ve siempre por qué le toca cada ejercicio.
- **Ejemplos resueltos** la primera vez que aparece un tipo de ejercicio y **pistas graduadas** que se retiran al practicar; segundo intento antes de ver la solución.
- **Simulacros con las reglas de la guía (p. 8)**: test de formulación (20 preguntas; apto con ≥ 14 aciertos y ≤ 4 fallos por apartado), test de prácticas (20 preguntas; −0,25 por fallo) y test de evaluación continua (4 + 4 + 2 + 1, con pregunta descriptiva autoevaluada con lista de comprobación).
- **Laboratorio interactivo**: tabla periódica (bloques, electronegatividad, energía de ionización, configuración y cajas de orbitales), simulador TRPECV, diagramas de orbitales moleculares, desintegración, moléculas 3D, redes cristalinas 3D, llenado de orbitales animado, valoración con EDTA y ensayo a la llama.
- **Progreso**: mapa de dominio con medallas, racha, logros, calibración de la seguridad, dominio estimado por RA, próximos repasos y actividad de las dos últimas semanas.
- **Profesorado**: analítica de ejercicios a partir de los registros anónimos que el alumnado decide exportar (acierto, uso de pistas, tiempo, errores frecuentes y propuestas que decide el profesorado), CSV, exportación a Moodle (GIFT) y la guía docente vista como datos.

## Qué hace el código y qué hace la IA

El **código** genera cada ejercicio a partir de una semilla (misma semilla → mismo ejercicio), calcula la solución, corrige, diagnostica, decide la ruta y aplica las reglas de los simulacros. Todo eso funciona **sin clave de IA y sin conexión**.

La **IA (opcional)**, con la clave de OpenAI, Google Gemini o Anthropic Claude de cada persona:
- da una **pista** sin revelar la solución: a la IA no se le envía la solución y, además, el código borra las frases de su respuesta que contengan la fórmula, el nombre o la cifra correcta;
- **explica un error** después de corregir, y la app avisa si menciona cifras que no están en el ejercicio;
- **comenta la pregunta descriptiva**: cada cita que la IA dice encontrar en la respuesta se comprueba literalmente en el texto del estudiante; las frases con notas o puntuaciones se eliminan. La IA no califica.

## Privacidad

Todo se guarda en el navegador (IndexedDB). A la IA solo sale lo que la persona pide revisar (el enunciado y su respuesta, o su texto de la descriptiva con correos, teléfonos y DNI enmascarados), y antes del primer envío se muestra la muestra exacta. El registro de actividad solo sale si el estudiante lo exporta: lleva un seudónimo aleatorio y, por defecto, no incluye respuestas.

## Datos e investigación

Diccionario del registro exportado (`inorganicia-registro/1`): `seudonimo`, `fecha` (al minuto), `gen` (tipo de ejercicio), `ra`, `lvl` (0-2), `ok` (acierto al primer intento), `ms` (tiempo), `pista`, `modo` (`practica`, `diag`, `sim-…`) y, solo si el estudiante lo autoriza, `resp` (respuesta errónea, máximo 40 caracteres).

La app produce los datos, pero no produce por sí sola evidencia publicable. Para investigar con ellos hace falta la aprobación del comité de ética (en la UMH, la Oficina de Evaluación de Proyectos), consentimiento informado, cumplimiento del RGPD e, idealmente, un diseño preregistrado (OSF) con grupo de comparación.

## Base pedagógica

Práctica de recuperación (Roediger y Karpicke, 2006, doi:10.1111/j.1467-9280.2006.01693.x), repaso espaciado (Cepeda et al., 2006, doi:10.1037/0033-2909.132.3.354), práctica intercalada (Rohrer y Taylor, 2007, doi:10.1007/s11251-007-9015-8), ejemplos resueltos con retirada gradual (Renkl y Atkinson, 2003, doi:10.1207/S15326985EP3801_3), feedback específico (Hattie y Timperley, 2007, doi:10.3102/003465430298487), carga cognitiva (Sweller et al., 1998, doi:10.1023/A:1022193728205), revisión de técnicas (Dunlosky et al., 2013, doi:10.1177/1529100612453266) y modelo Elo (Pelánek, 2016, doi:10.1016/j.compedu.2016.03.017). La app no adapta por «estilos de aprendizaje» (Pashler et al., 2008, doi:10.1111/j.1539-6053.2009.01038.x).

Versión 1.1: animaciones frente a imágenes estáticas (Höffler y Leutner, 2007, doi:10.1016/j.learninstruc.2007.09.013; Ploetzner et al., 2021, doi:10.1007/s11251-021-09541-w), pensamiento visoespacial en química (Wu y Shah, 2004, doi:10.1002/sce.10126), gamificación (Sailer y Homner, 2020, doi:10.1007/s10648-019-09498-w), autoexplicación (Bisra et al., 2018, doi:10.1007/s10648-018-9434-x), hipercorrección (Butterfield y Metcalfe, 2006, doi:10.1007/s11409-006-6894-z), recuperación espaciada (Latimier et al., 2021, doi:10.1007/s10648-020-09572-8), intercalado (Brunmair y Richter, 2019, doi:10.1037/bul0000209), intentar antes de la explicación (Sinha y Kapur, 2021, doi:10.3102/00346543211019105) y sensación de aprender frente a aprendizaje real (Deslauriers et al., 2019, doi:10.1073/pnas.1821936116).

## Análisis de la guía docente (autopsia)

Fuente: Guía Docente 1159 «Química General e Inorgánica», curso 2026-2027, validada el 25/06/2026.

**Ficha** (literal): código 1159 · Grado en Farmacia. Plan 2024 · Facultad de Farmacia · curso 1, semestre 2 · Básica · Castellano · 6 ECTS (Teoría 4, Práctica 2) · Departamento de Farmacología, Pediatría y Química Orgánica · Área de Química Inorgánica · Profesorado: MALLAVIA MARIN, RICARDO (responsable, teoría y práctica) y DIAZ PUERTAS, ROCIO (práctica). Competencias: no constan (el apartado «Competencias y resultados de aprendizaje» solo lista los objetivos 01-09).

**Alineación constructiva** (p. 2-5 y 7-8):
- RA01 (nomenclatura) → test-requisito de formulación. Es el único RA con instrumento específico y regla de aprobado explícita; la guía no declara ninguna actividad para practicarlo.
- RA02-RA07 → examen final de teoría (hasta 40 %) y tests de evaluación continua (hasta 30 %). La guía no indica qué RA mide cada pregunta.
- RA08-RA09 → nota de prácticas (hasta 30 %: informe, «interés, participación, asistencia») y test de prácticas.
- La práctica «Reacciones, estequiometria y nomenclatura química» (p. 4) no está asociada a ningún RA.

**Carga** (cronograma, p. 5-6): 150 h = 25 h/ECTS; 60 h dirigidas, 30 compartidas, 60 autónomas. La unidad 1 concentra 88 h (59 %) en 9 semanas con 7 temas de teoría y 4 prácticas; picos de 13 h/semana en las semanas 2-5; la semana 8 baja a 3 h.

**Evaluación** (p. 7-8):
- Pesos «hasta un 30 % / 30 % / 40 %»: suman 100, pero «hasta» no aclara cómo se calcula la nota si no se alcanza el máximo de una parte.
- «Interés, participación, asistencia» son criterios vagos dentro de la nota de prácticas.
- El test de prácticas exige «superar un cuatro»: no se aclara si 4,0 exacto basta (la app marca apto con 4,0 y lo dice).
- El examen final tiene «preguntas opcionales»: no se explica cómo funcionan.
- No constan la recuperación, la convocatoria extraordinaria ni si se conservan las notas parciales.
- El test de formulación es requisito, pero no puntúa en la nota final.

**Ambigüedades en los RA** (p. 2-3): verbos no observables en RA01 («Consolidar»), RA03 («Manejar»), RA07 («Descubrir») y RA08 («Familiarizar»). Propuestas medibles en `src/curriculum.js` (`raMedible`), p. ej. RA01: «Nombrar y formular compuestos inorgánicos binarios, hidróxidos, oxoácidos y oxisales según IUPAC 2005, con al menos 14 aciertos de 20».

**Bibliografía** (p. 6-7): ediciones antiguas (Moeller 1981, Basolo 1980, Shriver 1998, Petrucci 2003, Chang 2007); dos entradas de Petrucci y Chang sin año; los «Enlaces» aparecen sin URL en la versión impresa.

**Accesibilidad y equidad**: los tres tests se hacen con dispositivo electrónico (p. 8); no consta alternativa para quien no disponga de uno ni adaptaciones.

**Palancas**: el test-requisito de formulación sin práctica declarada; las preguntas numéricas, que valen 6 de 20 puntos en cada test de evaluación continua; la unidad 1, que concentra la mayor parte de la carga.

**Golpe de timón** (lo que construye esta versión): banco adaptativo de práctica de recuperación espaciada con ejercicios generados y corregidos por código, centrado en el test de formulación (14/20, ≤ 4 fallos por apartado) y en los cálculos que puntúan en los tests, cubriendo los 9 RA. *Cómo medirlo*: tasa de aptos en el test de formulación al primer intento y aciertos en las numéricas, frente a cursos anteriores, con permiso del comité de ética. *Riesgo principal*: entrenar solo el formato que genera la app y descuidar el desarrollo escrito del examen final (5 preguntas de 2 puntos); se mitiga en parte con la pregunta descriptiva.

## Límites

- No se ha medido todavía su efecto en estudiantes reales (ni el de la 1.0 ni el de las novedades de la 1.1).
- La gamificación tiene efectos pequeños y muy variables según el diseño; aquí se ha limitado a reforzar dominio y hábito.
- Los modelos 3D usan ángulos ideales y longitudes de enlace aproximadas; la valoración usa una constante condicional fija a pH 10; las líneas de emisión de la llama son aproximadas.
- Los nombres de química inorgánica en inglés y portugués, y los nombres de los ligandos de coordinación en los tres idiomas, deben revisarse con el profesorado frente a las recomendaciones IUPAC vigentes.
- Los datos de electronegatividad y energía de ionización cubren los elementos más usados, no toda la tabla.
- El examen final es de desarrollo: la app solo lo entrena en parte.
- Los pesos de los RA en la ruta (`peso` en `src/curriculum.js`) son una estimación nuestra: la guía no pondera por RA.
- Objetivo de accesibilidad WCAG 2.2 AA: comprobado con axe-core en todas las pantallas y en los tres idiomas; falta una revisión con usuarios de lectores de pantalla.
- LTI, SSO institucional y sincronización entre dispositivos necesitan servidor: no están en esta versión.

## Adaptarla a otra asignatura o universidad

1. Cambia `src/curriculum.js` (RA, temas, evaluación, pesos).
2. Ajusta o añade generadores en `src/generadores.js`; cada uno trae su solución calculada y su corrección.
3. Traduce las cadenas nuevas en `src/i18n.js` (`node tests/extrae_i18n.js` lista las claves).
4. `python3 build.py`, `node tests/logic_test.js` y `python3 tests/smoke_test.py`.

## Pruebas

- `node tests/logic_test.js`: 46 440 comprobaciones de la lógica pura (masas molares, configuraciones, TRPECV, orbitales moleculares, ajuste de las 25 ecuaciones, complejos, núclidos; los 25 generadores en 3 idiomas, 3 niveles y 60 semillas: la solución se acepta, una respuesta absurda se rechaza, no hay huecos y el resultado es determinista; reglas de los simulacros; en la 1.1, ángulos de todos los modelos 3D, coordinación de los complejos, llenado de orbitales, curva de valoración, racha, calibración, reto diario y logros).
- `python3 tests/smoke_test.py`: interfaz completa con IA simulada (filtro de fugas, citas inventadas, notas eliminadas, tres proveedores y selector de modelos, error 429 traducido), descargas, persistencia, idiomas, sin red, móvil, axe-core (también en las nueve pestañas del laboratorio y en la práctica con 3D) y CPU ×4; en la 1.1, giro del 3D con teclado, seguridad, autoexplicación, reto diario y logros.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche), Ricardo Mallavia Marín (Universidad Miguel Hernández de Elche) y Rocío Díaz Puertas (Universidad Miguel Hernández de Elche, IDiBE).

A partir de la Guía Docente 2026-2027 de la asignatura 1159 «Química General e Inorgánica» (Grado en Farmacia, UMH), impartida por Ricardo Mallavia Marín y Rocío Díaz Puertas.

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573) · Ricardo Mallavia Marín [0000-0001-8058-1009](https://orcid.org/0000-0001-8058-1009) · Rocío Díaz Puertas [0000-0002-3288-5697](https://orcid.org/0000-0002-3288-5697)

## Cómo citar

Borrás Rocher, F., Mallavia Marín, R. y Díaz Puertas, R. (2026). *InorgánicIA* (v1.1.0) [Software]. DOI: [10.5281/zenodo.24786551](https://doi.org/10.5281/zenodo.24786551)

## Licencia

MIT. Véase [LICENSE](LICENSE).
