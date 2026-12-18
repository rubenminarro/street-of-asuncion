# Pendientes y preguntas abiertas — Street of Asunción (SOA)

> **Estado del documento:** APROBADO (2026-12-17).
> **Tipo de documento:** preguntas abiertas y decisiones pendientes.
> **Última actualización:** 2026-12-18.

Nada de lo que figura aquí está aprobado. Cuando un punto se apruebe, se pasa a `docs/decisiones.md` y se marca aquí como resuelto.

---

## 1. Consistencia

- [x] **Ejército Paraguayo y D-016.** Resuelto el 2026-12-17: el pasado militar de Arturo corresponde a una institución ficticia, las Fuerzas Terrestres de Paraguay (D-040).
- [ ] Nombre definitivo de la institución militar ficticia. «Fuerzas Terrestres de Paraguay» es provisional.

## 2. Personajes

### Arturo Benítez
- [ ] Apariencia física y vestimenta.
- [ ] Grado o cinturón de Karate.
- [ ] Trayectoria entre su salida de las Fuerzas Terrestres (25 años) y su trabajo en la empresa logística.
- [ ] Nombre y características de su padre.
- [ ] Identidad de sus amigos de confianza.
- [ ] Detalles de su recuperación.
- [ ] Desarrollo de su relación con Valeria.

### Valeria Acosta
- [ ] Nombre y características de sus padres.
- [ ] Hospital específico donde trabaja.
- [ ] Nombre del departamento o barrio donde vive.
- [ ] Edad exacta a la que comenzó Taekwondo.
- [ ] Grado o cinturón alcanzado.
- [ ] Apariencia física y vestimenta.
- [ ] Detalles del encuentro con Arturo y de la ayuda que le presta.
- [ ] Desarrollo posterior de su relación con Arturo.
- [ ] Defectos de personalidad concretos.
- [ ] Motivos personales concretos por los que está cerca del Mercado 4.

### Compañero de Arturo
- [ ] Nombre y biografía.
- [ ] Relación con Arturo.

### Antagonistas
- [ ] Dirigente que ordena la emboscada.
- [ ] Existencia de un empresario antagonista concreto.
- [ ] Estructura interna de RED y de su facción mafiosa.

## 3. Historia

- [ ] Método concreto de la emboscada.
- [ ] Naturaleza de las actividades ilegales, el incidente sospechoso y la documentación.
- [ ] Cómo descubre la facción que Arturo y su compañero tienen información.
- [ ] Nombre de la empresa logística.
- [ ] Estructura de la campaña. Antes se propusieron seis capítulos, sin aprobar.
- [ ] Capítulo 1. Antes se propuso el título «La última entrega», sin aprobar y por revisar.
- [ ] Desenlace.
- [ ] Vigencia de los nombres provisionales anteriores: Ricardo Salcedo (antagonista) y Ramón Duarte (primer jefe intermedio). No se usan mientras no se confirmen.

## 4. Violencia y contenido

- [ ] **D3 (reabierta):** ¿algún antagonista puede morir en la narrativa por causas ajenas al protagonista? Necesita una nueva decisión.
- [ ] Tratamiento visual y narrativo del narcotráfico (D-036).
- [ ] Registro de lenguaje de cada personaje o grupo de personajes (D-037). La revisión de violencia proponía, sin que esté aprobado:
  - Jopará y lenguaje vulgar en los matones.
  - Registro popular con malas palabras ocasionales en el protagonista.
  - Español formal en el antagonista.
  - Guaraní en momentos de carga emocional, con subtítulos.

## 5. Diseño del combate (fase posterior)

- [ ] Armas de fuego de Arturo (D-019): frecuencia, munición y tipos de armas.
- [ ] Uso de armas de fuego por los enemigos.
- [ ] Representación de los enemigos derrotados con armas de fuego dentro de la convención de D-031.
- [ ] Comparación entre machete y katana: si conviven, si una reemplaza a la otra o si alguna se descarta (D-034).
- [ ] Efectos de combate propuestos en la revisión de violencia, sin aprobar: impactos con destello, *hitstop*, vibración de pantalla en golpes fuertes, caídas con rebote, lanzamientos contra enemigos y escenario, y ausencia de remates y daños anatómicos visibles.

## 6. Bloque 0 — Visión

- [ ] Revisión y aprobación de las secciones 1 a 9 del borrador de visión. Solo después se creará `docs/00_vision.md`.
- [ ] Confirmar las referencias modernas complementarias: Streets of Rage 4, TMNT: Shredder's Revenge y River City Girls.
- [ ] Pilares de diseño. El borrador proponía cuatro, escritos para el protagonista electricista; hay que revisarlos.
- [ ] Creación de `CLAUDE.md`.

## 7. Producción y negocio

- [ ] Quién hará el arte y el audio; plazo aproximado.
- [ ] Posible revisor paraguayo para el guion, el guaraní y el jopará.
- [ ] Comprobación de marca y disponibilidad comercial del nombre (D-001).
- [ ] Uso concreto de guaraní y jopará en el guion (D-037).
- [ ] Idiomas de traducción.
- [ ] Alcance del MVP: un escenario, tres enemigos y un jefe, pendiente de revisión.

## 8. Sistemas de juego, progreso y UX

Puntos que las decisiones D-042 a D-131 y UX-01 dejan abiertos de forma expresa, más los vacíos detectados al incorporarlas.

### Definidos como pendientes en las propias decisiones
- [ ] Distribución definitiva de teclas y botones, a definir en el diseño detallado del combate (D-042).
- [ ] Criterios de puntuación (D-045).
- [ ] Cantidad de respaldos y tiempo de conservación (D-047).
- [ ] Ajustes concretos de cada nivel de dificultad, a definir durante el balance (D-051).
- [ ] Cantidad de vidas y continuaciones por dificultad, y reglas exactas, a definir en balance y prototipado (D-052). Al cambiar la dificultad, la cantidad disponible se conserva y la nueva dificultad rige las reglas futuras (D-068). Incluye la «cantidad inicial de vidas del escenario» a la que se vuelve al continuar o al reiniciar (D-076, D-078, D-091, D-096, D-098, D-110).
- [ ] Diseño visual definitivo de los menús (UX-01).
- [ ] Ubicaciones concretas de los checkpoints de cada escenario, pendientes de diseño (D-073). Requiere además clasificar cada escenario como corto, mediano o largo.
- [ ] Ajuste de los porcentajes de salud al reaparecer (75 %, 50 % y 35 %), valores iniciales sujetos a pruebas (D-074, D-101).
- [ ] Porcentajes de recuperación de salud al perder una vida conservando otras, por dificultad (D-094, D-107). Son distintos de los porcentajes de D-074, que rigen al utilizar una continuación.
- [ ] Umbrales de puntuación por dificultad para conceder vidas extra (D-077). D-116 solo define el comportamiento de los umbrales ya alcanzados al reiniciar; los valores numéricos siguen pendientes.
- [ ] Máximo de vidas permitido (D-077, D-091, D-110, D-116).
- [ ] Escenarios con excepción explícita que permitan conservar armas al continuar, si los hay (D-079, D-102).
- [ ] Punto de reaparición al perder una vida sin agotarlas, establecido por el diseño de cada escenario, y reglas específicas de los encuentros que no mantengan el progreso (D-094).
- [ ] Lista concreta de consumibles, objetos del escenario, objetos permanentes y armas recogibles de cada escenario, dentro de la clasificación de D-102 a D-106.
- [ ] Capacidad máxima del inventario de consumibles (D-117, D-119).
- [ ] Comandos concretos para utilizar los consumibles del inventario (D-117), dentro de la distribución de controles (D-042).
- [ ] Lista definitiva de consumibles y sus efectos (D-103, D-117).
- [x] **Posición de las opciones Galería y Estadísticas dentro del orden del menú principal (D-049, D-099).** Resuelto el 2026-12-18: Galería y Estadísticas ocupan los puestos 4 y 5 del menú principal; D-113 reemplaza a D-049 y D-099 se conserva como antecedente (D-113).

### Detectados al incorporar las decisiones
- [x] **Pérdida de vidas y agotamiento de continuaciones.** Resuelto el 2026-12-17: con continuaciones disponibles se continúa desde el último checkpoint consumiendo una; al agotarlas se produce un Game Over definitivo con Reiniciar escenario y Volver al menú principal (D-065).
- [x] **Tras un Game Over definitivo (D-065): alcance de «Reiniciar escenario» y si las continuaciones se recuperan al reiniciar (D-052, D-056).** Resuelto el 2026-12-17: el escenario se reinicia desde su principio, con enemigos, jefes, objetos y eventos restablecidos; se conserva la puntuación acumulada y el progreso de escenarios anteriores, y las continuaciones gastadas no se recuperan automáticamente (D-069). Siguen abiertos los puntos derivados que figuran más abajo.
- [x] **Cambio de dificultad: resultados, récords y continuaciones.** Resuelto el 2026-12-17: el cambio rige desde que se hace, no altera resultados anteriores y los récords se registran según la dificultad vigente al obtenerlos (D-067). Las continuaciones disponibles se conservan y la nueva dificultad rige las reglas futuras (D-068). Completado el 2026-12-18 con D-129: el cambio no otorga ni quita continuaciones; cada resultado se registra en la categoría de la dificultad activa al completar el escenario y los récords anteriores permanecen en sus categorías; y las estadísticas de la campaña principal reflejan la partida completa, sin dividirse, reiniciarse ni alterarse por el cambio, conservando como referencia la dificultad activa al finalizar la campaña (D-129).
- [x] **Dificultad guardada en la campaña.** Resuelto el 2026-12-17: la dificultad elegida desde las opciones queda guardada en la campaña y se mantiene al continuarla (D-067), en coherencia con el grupo «Campaña actual» (D-062).
- [x] Definir cómo se almacenan y conservan las estadísticas de la campaña actual y cómo se relacionan con el historial de campañas y las estadísticas generales de D-066, manteniendo la separación de datos establecida en D-062. Resuelto el 2026-12-18: las estadísticas de la campaña actual se actualizan durante toda la partida, se conservan al volver al menú, cerrar el juego o ante un cierre inesperado, y al finalizar la campaña pasan al historial como registro definitivo; las estadísticas generales son acumulativas y permanentes en el perfil, incluyen campañas y repeticiones, no se reinician con una nueva campaña y solo se eliminan al borrar los datos locales (D-064); la pantalla de estadísticas generales distingue totales generales, campañas y repeticiones; y la contabilización evita duplicaciones al pasar al historial, en las repeticiones y al reiniciar un escenario (D-130). Precisado el 2026-12-18 por D-131: se contabilizan todas las derrotas de enemigos, incluidas las repetidas tras restaurar un checkpoint; las estadísticas generales conservan la actividad de los intentos descartados por reinicio, sin récord ni repetición completada; y una campaña sustituida por una nueva se archiva en el historial como «Interrumpida», sin volver a sumar sus estadísticas a los totales generales (D-131).
- [ ] **Ubicación y frecuencia de los checkpoints dentro de cada escenario (D-043, D-063).** Parcialmente resuelto el 2026-12-17: se ubican en puntos concretos y no por tiempo o distancia (D-070), se activan automáticamente con aviso visual y sonoro (D-071), su cantidad depende de la longitud del escenario (D-073) y habrá uno previo a cada jefe importante cuando el diseño lo permita (D-082). Desde el 2026-12-18, derrotar a un jefe importante genera además un guardado especial (D-092, D-093). Falta: las ubicaciones concretas (ver «Definidos como pendientes»).
- [ ] **Contenido concreto de las galerías y del archivo narrativo, y criterios de desbloqueo de cada elemento (D-053, D-057).** Parcialmente resuelto el 2026-12-17: el desbloqueo es automático y sin coleccionables ni desafíos (D-085); se definieron el contenido de cada galería y de las fichas de enemigos (D-086 a D-089) y la organización en tres categorías con pantallas en cuadrícula (D-090); el 2026-12-18 se definieron el acceso desde el menú principal (D-099) y la navegación en cuadrícula (D-100). Falta: la lista concreta de personajes, enemigos, ilustraciones, escenas y documentos, y el acontecimiento o escenario que desbloquea cada elemento; depende de la estructura de la campaña (sección 3).
- [x] **Acceso a la sección de desbloqueables y a la sección de estadísticas.** Resuelto el 2026-12-18: el menú principal incorpora las opciones independientes Galería y Estadísticas, y las estadísticas quedan fuera de la galería (D-099). La posición de ambas opciones en el menú se resolvió después con D-113.
- [x] **Cuadrícula de D-090 frente a las listas verticales de UX-01.** Resuelto el 2026-12-18: la cuadrícula es una excepción específica de las galerías, con navegación en cuatro direcciones con teclado y mando; los demás menús conservan las listas verticales (D-100).
- [x] **Pérdida de una vida sin agotarlas todas.** Resuelto el 2026-12-18: Arturo reaparece en el punto que establece el diseño del escenario, recupera salud según la dificultad, pierde los consumibles, conserva el arma equipada si corresponde y se mantienen los enemigos derrotados y el progreso del escenario (D-094). Siguen pendientes los puntos de reaparición concretos y la cantidad de salud que se recupera (ver abajo y «Definidos como pendientes»).
- [x] **Estado al retomar la campaña desde el menú o después de cerrar el juego.** Resuelto el 2026-12-18: se recupera exactamente el estado del último checkpoint (salud al activarlo, vidas, arma equipada, objetos del escenario y progreso de enemigos y eventos), sin penalizaciones de continuación (D-095).
- [x] **Salud predeterminada «para ese checkpoint» (D-072) frente a salud por dificultad (D-074).** Resuelto el 2026-12-18: depende exclusivamente de la dificultad, no de la ubicación del checkpoint (D-101).
- [x] **Objetos conservados (D-072) frente a objetos perdidos al continuar (D-081).** Resuelto el 2026-12-18: los objetos del escenario conservan su estado; los consumibles y las armas recogidas se pierden al continuar, salvo excepciones diseñadas para las armas (D-102).
- [x] **Vidas adicionales al continuar (D-076, D-078).** Resuelto el 2026-12-18: las vidas vuelven a la cantidad inicial del escenario y se conservan las vidas extra guardadas en el checkpoint, con el máximo permitido como tope; los umbrales ya usados no vuelven a conceder vidas (D-091).
- [x] **Guardado al derrotar a un jefe (D-083 frente a D-043 y D-063).** Resuelto el 2026-12-18: derrotar a un jefe importante genera un punto de guardado especial equivalente a un checkpoint (D-092). El caso de los jefes no importantes se resolvió después con D-108 (ver abajo).
- [x] **Puntuación al reiniciar tras un Game Over definitivo (D-069).** Resuelto el 2026-12-18: la puntuación del escenario vuelve a cero, se conserva la de los escenarios anteriores y el intento fallido no cuenta para el récord (D-097).
- [x] **Partida con cero continuaciones tras reiniciar el escenario (D-069).** Resuelto el 2026-12-18: al reiniciar se recuperan las vidas iniciales, sin continuaciones adicionales (D-098).
- [x] **«Reiniciar escenario» desde la pausa (D-048).** Resuelto el 2026-12-18: se reinicia desde el principio con las vidas iniciales, sin consumir continuaciones, con la puntuación del escenario a cero y conservando el progreso de escenarios anteriores (D-096, D-097).
- [x] **Criterio para considerar «importante» a un jefe (D-073, D-082).** Resuelto el 2026-12-18 (D-093).
- [ ] **Catálogo de consumibles, objetos del escenario y objetos permanentes (D-080).** Parcialmente resuelto el 2026-12-18: la clasificación inicial está definida (D-102 a D-106). Falta la lista concreta de objetos de cada escenario (ver «Definidos como pendientes»), a definir con el diseño del combate y de los escenarios.
- [x] **Salud al perder una vida frente a salud al utilizar una continuación (D-074, D-075, D-094).** Resuelto el 2026-12-18: activar un checkpoint no recupera salud; al perder una vida conservando otras se aplican porcentajes propios por dificultad, distintos de los de D-074; al utilizar una continuación rigen los porcentajes de D-074 (D-107). Los porcentajes por pérdida de una vida siguen pendientes (ver «Definidos como pendientes»).
- [x] **Jefes no importantes derrotados sin un checkpoint posterior (D-083, D-092, D-093).** Resuelto el 2026-12-18: todos los jefes derrotados quedan registrados en el progreso de campaña, pero solo los importantes generan el guardado especial; un jefe no importante puede reaparecer al continuar desde un checkpoint anterior (D-108). La compatibilización con D-083 y D-084 se resolvió después con D-114 (ver abajo).
- [x] **Volver al menú principal tras un Game Over definitivo y usar «Continuar» (D-095, D-098).** Resuelto el 2026-12-18: la campaña queda marcada como interrumpida por Game Over, «Continuar» no reanuda directamente ese escenario y se conserva el progreso confirmado de los escenarios anteriores (D-109). Los puntos derivados se resolvieron después con D-115 (ver abajo).
- [x] **Vidas extra (D-091) al reiniciar el escenario desde la pausa (D-096) o tras un Game Over definitivo (D-098).** Resuelto el 2026-12-18: se recuperan las vidas iniciales, se conservan las vidas adicionales guardadas en escenarios anteriores, se pierden las obtenidas durante el intento reiniciado y se respeta el máximo (D-110). El punto derivado sobre los umbrales se resolvió después con D-116 (ver abajo).
- [x] **Consumibles que Arturo lleve en el momento de un checkpoint (D-095).** Resuelto el 2026-12-18: al retomar desde el menú o tras cerrar el juego se recuperan los consumibles registrados en el checkpoint; al utilizar una continuación se pierden, conforme a D-081 (D-111).
- [x] **Evidencias que son a la vez objeto del escenario (D-104) y elemento del archivo narrativo (D-105).** Resuelto el 2026-12-18: son dos representaciones del mismo descubrimiento narrativo, no dos coleccionables; al repetir el escenario la evidencia puede reaparecer sin duplicar ni borrar el registro narrativo (D-112).
- [x] **Compatibilizar D-108 con D-083 y D-084.** Resuelto el 2026-12-18: los jefes importantes permanecen derrotados en la campaña principal y no reaparecen al continuar desde checkpoints anteriores (D-083, D-084); los jefes no importantes pueden reaparecer si se continúa desde un checkpoint anterior a su combate (D-108); en ambos casos se conserva el registro de la derrota en el progreso de campaña (D-114).
- [x] **«Continuar» en una campaña interrumpida por Game Over (D-109).** Resuelto el 2026-12-18: tras volver al menú después de un Game Over definitivo, «Continuar» queda deshabilitado; el jugador puede iniciar una nueva campaña o repetir escenarios desbloqueados, y las repeticiones no reanudan ni recuperan la campaña interrumpida (D-115).
- [x] **Umbrales de puntuación en un intento reiniciado (D-077, D-097, D-110).** Resuelto el 2026-12-18: los umbrales alcanzados durante el intento fallido quedan registrados como utilizados y no vuelven a conceder vidas, aunque las vidas obtenidas en ese intento se pierdan al reiniciar; las vidas adicionales conservadas antes del intento siguen disponibles (D-116). Los valores numéricos de umbrales y máximo siguen pendientes (ver «Definidos como pendientes»).
- [x] **Consumibles «que Arturo lleva» (D-094, D-111).** Resuelto el 2026-12-18: existe un inventario limitado de consumibles y el jugador decide cuándo utilizarlos mediante un comando específico; el inventario se registra en el checkpoint y se pierde al utilizar una continuación (D-117). La capacidad, los comandos y la lista de consumibles siguen pendientes (ver «Definidos como pendientes»).
- [x] **Campaña interrumpida por Game Over (D-098, D-115).** Resuelto el 2026-12-18: al volver al menú tras un Game Over definitivo, la campaña se considera finalizada por Game Over y pasa al historial de campañas (D-066); se conservan sus datos históricos y permanentes (estadísticas, puntuaciones, progreso narrativo, jefes derrotados y desbloqueables); no puede reanudarse mediante «Continuar»; el jugador puede iniciar una nueva campaña o repetir escenarios desbloqueados; y al iniciar una nueva campaña se muestra la confirmación de D-050. «Progreso confirmado conservado» significa que esos datos siguen disponibles, no que la campaña pueda reanudarse (D-118).
- [x] **Inventario lleno (D-117).** Resuelto el 2026-12-18: el consumible nuevo permanece en el escenario, sin sustitución automática; el jugador puede utilizar un consumible para liberar espacio y recogerlo; si no lo recoge, el objeto sigue las reglas generales de persistencia del escenario y los checkpoints (D-119). La capacidad máxima sigue pendiente (ver «Definidos como pendientes»).
- [x] **Consumibles al perder una vida conservando otras (D-094, D-117).** Resuelto el 2026-12-18: al perder una vida el inventario de consumibles queda vacío; los consumibles que permanecen en el escenario no se pierden; y no se recupera el inventario registrado en el checkpoint anterior (D-120). Se distingue de retomar desde el menú o tras cerrar el juego, que recupera el inventario del checkpoint (D-111), y de utilizar una continuación, que hace reaparecer a Arturo sin consumibles (D-081).
- [x] **Retomar desde el menú después de perder una vida posterior al último checkpoint (D-063, D-078, D-095, D-111, D-120).** Resuelto el 2026-12-18: al perder una vida, la pérdida de consumibles y la actualización de las vidas restantes son inmediatas y se mantienen aunque el jugador cierre el juego o vuelva al menú antes del siguiente checkpoint; al retomar se recupera el progreso del último checkpoint, pero no se restauran las vidas ni los consumibles perdidos después de ese guardado; el resto del estado del checkpoint se conserva conforme a D-095 (D-121).
- [x] **Consumibles no recogidos (D-119).** Resuelto el 2026-12-18: los consumibles encontrados y no recogidos permanecen disponibles en su ubicación y no desaparecen al perder una vida; su disponibilidad se registra al activar un checkpoint y se restaura conforme a ese registro al retomar desde el checkpoint o al utilizar una continuación; los que aparecieron después del checkpoint se restablecen según el estado inicial de esa parte del escenario (D-122). Los consumibles recogidos pasan al inventario y siguen sus propias reglas (D-117, D-120, D-121).
- [x] **Persistencia de penalizaciones entre checkpoints y ante cierres inesperados (D-043, D-063, D-078, D-095, D-120, D-121).** Resuelto el 2026-12-18: el progreso sigue guardándose solo en los checkpoints, mientras que las penalizaciones posteriores (vidas y consumibles perdidos) se registran de forma inmediata y por separado, y ese registro debe mantenerse ante cierres normales e inesperados; al retomar se recupera el último checkpoint y se aplican las penalizaciones registradas desde entonces, sin guardar otros avances no confirmados (D-123). Al utilizar una continuación se aplican las penalizaciones acumuladas, se reaparece en el checkpoint conforme a D-072, D-076 y D-091 y el registro se reinicia, de modo que ninguna penalización se aplica dos veces (D-124). Planteamiento original: D-121 establece que las vidas y los consumibles perdidos después del último checkpoint no se recuperan al cerrar el juego o volver al menú. Sin embargo, el guardado se realiza mediante checkpoints (D-043) y al abandonar antes del siguiente solo se pierde el avance no guardado (D-063). Falta definir: cómo se registran las penalizaciones producidas entre dos checkpoints; cómo se garantiza su persistencia al cerrar normalmente el juego; y qué sucede si el juego se cierra inesperadamente justo después de perder una vida y antes de registrar esa penalización.
- [x] **Reaparición de consumibles recogidos y posteriormente perdidos (D-080, D-104, D-111, D-117, D-119, D-120, D-121, D-122).** Resuelto el 2026-12-18: un consumible recogido deja de estar disponible en el escenario; si después se pierde al perder una vida (D-120), no reaparece aunque el jugador vuelva al menú o cierre el juego antes del siguiente checkpoint, y la pérdida se conserva mediante el registro de penalizaciones (D-123). Los consumibles nunca recogidos siguen sujetos a D-122 (D-125). Planteamiento original: Caso por aclarar: 1. Arturo activa un checkpoint; 2. recoge un consumible después de ese checkpoint; 3. pierde una vida y, conforme a D-120, pierde todos los consumibles de su inventario; 4. el jugador vuelve al menú antes de alcanzar otro checkpoint; 5. al retomar desde el último checkpoint, D-122 puede hacer que el consumible vuelva a aparecer en el escenario. Falta definir si esa reaparición está permitida o si supondría recuperar indirectamente un consumible que D-120 y D-121 establecen que se perdió definitivamente.
- [x] **Consumibles recogidos y perdidos antes de utilizar una continuación (D-072, D-076, D-081, D-111, D-120, D-122, D-123, D-124, D-125).** Resuelto el 2026-12-18: recoger un consumible lo retira definitivamente del escenario y, si Arturo lo pierde al morir, la pérdida queda registrada como definitiva; al utilizar una continuación se restaura el escenario conforme al checkpoint, pero se respetan esas pérdidas, y el reinicio del registro de penalizaciones de D-124 no las revierte. Los consumibles nunca recogidos siguen sujetos a D-122 (D-126). Planteamiento original: Caso por aclarar: 1. Arturo activa un checkpoint; 2. recoge un consumible después de ese checkpoint; 3. pierde una vida y, conforme a D-120, pierde todos los consumibles de su inventario; 4. el jugador agota las vidas y utiliza una continuación; 5. D-124 establece que se aplican las penalizaciones acumuladas y después se reinicia el registro de penalizaciones (D-123); 6. D-122 permite restaurar la disponibilidad de los consumibles posteriores al checkpoint según el estado inicial de esa parte del escenario; 7. como consecuencia, el consumible recogido y posteriormente perdido podría reaparecer después de utilizar la continuación. D-125 solo establece su no reaparición cuando el jugador vuelve al menú o cierra el juego antes del siguiente checkpoint. Falta decidir si ese consumible debe permanecer perdido definitivamente también después de utilizar una continuación, o si se permite su reaparición.
- [x] **Consumibles recogidos después del checkpoint y no perdidos, al retomar desde el menú o tras cerrar el juego (D-095, D-111, D-120, D-121, D-123, D-124, D-126).** Resuelto el 2026-12-18: si el jugador vuelve al menú principal o cierra el juego antes de alcanzar otro checkpoint, al retomar se restaura el estado del último checkpoint; el inventario contiene únicamente los consumibles registrados en ese checkpoint (D-095, D-111), y los consumibles recogidos después de ese checkpoint y no perdidos por muerte vuelven a aparecer en sus ubicaciones originales del escenario. Los recogidos y posteriormente perdidos por muerte siguen D-120 y D-126, y los nunca recogidos, D-122. Las pérdidas definitivas de consumibles se conservan en un registro persistente independiente del registro temporal de penalizaciones de D-123: el reinicio de ese registro al utilizar una continuación (D-124) no revierte las pérdidas ya consolidadas ni hace reaparecer los consumibles perdidos, y el registro persistente permite aplicarlas al restaurar el escenario desde un checkpoint (D-127). Planteamiento original: Caso por aclarar: 1. Arturo activa un checkpoint; 2. después recoge uno o varios consumibles; 3. no pierde ninguna vida ni utiliza una continuación; 4. el jugador vuelve al menú o cierra el juego antes de alcanzar otro checkpoint. D-095 y D-111 establecen que al retomar se recupera el estado del último checkpoint, incluido el inventario registrado en ese momento; D-126 establece que recoger un consumible lo retira definitivamente del escenario; y D-123 registra las penalizaciones posteriores al checkpoint, pero contempla pérdidas por penalización y no aclara expresamente este caso. Como consecuencia, un consumible recogido después del checkpoint podría desaparecer tanto del escenario como del inventario al retomar la partida, sin haber sido perdido por muerte. A diferencia de los consumibles nunca recogidos, sujetos a D-122, este caso no tiene una regla expresa. Falta definir qué sucede con esos consumibles al retomar. Forma parte de este mismo pendiente definir dónde y cómo se conservan las pérdidas definitivas ya consolidadas cuando D-124 reinicia el registro de penalizaciones: el registro temporal se reinicia, pero esas pérdidas deben seguir siendo reconocibles para que D-126 pueda aplicarse correctamente.
- [x] **Alcance de la pérdida definitiva de consumibles en D-126 (D-069, D-084, D-096, D-120, D-122, D-125, D-126).** Resuelto el 2026-12-18: la pérdida definitiva de los consumibles recogidos y posteriormente perdidos por muerte se aplica al intento actual de campaña, incluidas sus continuaciones, conforme a D-124, D-126 y D-127; al reiniciar un escenario (D-069, D-096) o al repetir un escenario completado mediante el selector (D-084), los consumibles vuelven a su estado inicial y las pérdidas definitivas de intentos anteriores no se trasladan al nuevo intento (D-128). Planteamiento original: D-126 establece que los consumibles recogidos y posteriormente perdidos no reaparecen al utilizar una continuación. Sin embargo, D-069 y D-096 establecen que al reiniciar un escenario se restablecen sus objetos, y D-084 establece que al repetir un escenario se reintroducen sus elementos y jefes conforme a las reglas de repetición. Falta precisar si la pérdida «definitiva» de D-126 se limita al intento actual de campaña o si también debe mantenerse al reiniciar o repetir el escenario.
- [ ] Contenido del menú de opciones: ajustes de audio, pantalla y preferencias (D-062).
- [ ] Si el ratón tendrá algún soporte en los menús, además de la navegación obligatoria sin ratón (UX-01).
- [ ] Documento específico de UX: por ahora UX-01 vive en `docs/decisiones.md`. Valorar crear un documento de UX cuando haya flujos de menús o decisiones de HUD que detallar.
