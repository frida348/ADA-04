# ADA‑04 · Revisión de especificaciones
Frida Pineda Alvarado · Ingeniería de Software asistida por IA · UADY

## 1. Especificación original

> FEATURE: Customer Search
>
> We need a customer search feature for the application.  
> The user should be able to search customers quickly by name or email.  
> The search should be easy to use and return relevant results.  
> It should support partial matches and work well with large numbers of customers.  
> Results should be displayed in a useful order, with the most relevant customers first.  
> If no customers are found, show an appropriate message.  
> The search should be secure and should not expose sensitive customer information.  
> It should be fast enough for normal use.  
> The feature should work on mobile and desktop.

La columna de preguntas reúne las decisiones para el Product Owner. Los requisitos y escenarios de las secciones siguientes constituyen una propuesta comprobable, pendiente de validación. Los umbrales y datos de prueba son provisionales.

## 2. Hallazgos clasificados y preguntas para el Product Owner

ID | Elemento y problema | Clasificación | Consecuencia | Pregunta
--- | --- | --- | --- | ---
A01 | “Quickly” carece de métrica. | Rendimiento, requisito no funcional incompleto | El mismo tiempo puede recibir evaluaciones distintas. | ¿Qué percentil y latencia se aceptan, y desde qué evento se miden?
A02 | “Large numbers” carece de volumen. | Rendimiento, requisito no funcional incompleto | Una prueba con pocos registros no representa producción. | ¿Cuántos clientes habrá al lanzamiento y al año?
A03 | “Normal use” carece de carga definida. | Rendimiento, requisito no funcional incompleto | Un único usuario no cubre la concurrencia. | ¿Cuántas búsquedas simultáneas y por segundo se esperan?
A04 | “By name or email” admite campos separados o unificados. | Ambigüedad semántica, UX/interfaz | Cambian el flujo y los resultados de una consulta. | ¿Un campo debe consultar ambos atributos?
A05 | “Partial matches” admite prefijo, subcadena o palabras. | Ambigüedad semántica, regla de negocio ausente | “mar” podría encontrar o excluir “Amaro”. | ¿Qué tipo de coincidencia se permite en cada campo?
A06 | “Relevant” no define prioridad entre coincidencias. | Criterio de aceptación ausente, regla de negocio ausente | El primer resultado puede variar entre interpretaciones. | ¿Una coincidencia exacta en correo debe superar un prefijo en nombre?
A07 | “Useful order” carece de desempate. | Regla de negocio ausente | Elementos con el mismo rango pueden cambiar de página. | ¿Qué orden debe mantenerse entre coincidencias equivalentes?
A08 | La consulta vacía o en blanco carece de regla. | Caso límite no definido, seguridad/privacidad | Un envío accidental podría listar el padrón visible. | ¿Se rechaza la consulta sin texto o se muestra un listado?
A09 | La normalización queda abierta. | Regla de negocio ausente, caso límite no definido | “JOSE”, “José” y “Jose” podrían devolver conjuntos distintos. | ¿Se ignoran mayúsculas, tildes o espacios internos?
A10 | El manejo de signos y longitud queda abierto. | Caso límite no definido, UX/interfaz | Un correo con “+” podría quedar fuera por una validación incorrecta. | ¿Qué signos y longitudes admite la búsqueda?
A11 | “Appropriate message” no define texto ni estados. | UX/interfaz, criterio de aceptación ausente | Una falla podría confundirse con cero coincidencias. | ¿Qué mensajes se muestran al no encontrar resultados y al fallar?
A12 | “Secure” no define autorización. | Seguridad/privacidad, regla de negocio ausente | Resultados o indicadores de continuación pueden revelar registros fuera de alcance. | ¿Quién puede buscar y qué clientes puede ver?
A13 | “Sensitive” no define campos permitidos. | Seguridad/privacidad, alcance | Un dato oculto en pantalla podría seguir presente en la respuesta. | ¿Se permite buscar por correo y quién puede verlo?
A14 | Muchos resultados sin manejo definido. | Rendimiento, UX/interfaz | Una lista extensa dificulta revisar resultados y aumenta el tamaño de respuesta. | ¿Qué tamaño de página y navegación se requieren?
A15 | “Easy to use” no define ninguna tarea verificable. | UX/interfaz, criterio de aceptación ausente | Dos evaluadores pueden discrepar sobre el mismo flujo. | ¿Qué acciones debe completar el usuario y con qué controles?
A16 | “Mobile and desktop” no define tamaños ni compatibilidad. | Alcance, requisito no funcional incompleto | Una vista usable en escritorio puede recortar controles en móvil. | ¿Qué navegadores y anchos mínimos se aceptan?

## 3. Requisitos funcionales propuestos

ID | Comportamiento verificable | Verificación
--- | --- | ---
FR-01 | Un usuario con permiso puede enviar una sola consulta con el control “Buscar”. La consulta evalúa nombre y correo mediante OR dentro del conjunto autorizado. Cada cliente aparece una vez. | Buscar con coincidencias en ambos campos de un mismo cliente y con coincidencias en clientes distintos.
FR-02 | Quitar espacios de los extremos. Aceptar de 1 a 254 caracteres Unicode después del recorte. Fuera de ese rango, mostrar “Escribe entre 1 y 254 caracteres” sin ejecutar la búsqueda. | Probar blanco y longitudes 1, 254 y 255 tras el recorte.
FR-03 | Comparar por subcadena literal tras normalizar a NFC y aplicar casefold Unicode al término y al atributo. Conservar acentos, espacios internos y signos. | Probar variación de caja, acento, composición Unicode y signo “+”.
FR-04 | Ordenar por mejor coincidencia en cualquier atributo: exacta, prefijo y subcadena interior. Desempatar por nombre normalizado en orden ascendente de puntos de código y luego por ID único ascendente. | Comparar la secuencia de IDs esperada usando coincidencias y empates en un conjunto controlado.
FR-05 | Mostrar hasta 20 resultados por página. Habilitar “Siguiente” solo si hay más coincidencias autorizadas y volver a la primera página al enviar una nueva consulta. Para un padrón fijo, navegar sin omisiones ni duplicados. | Probar con 20 y 21 coincidencias y enviar otra consulta desde la segunda página.
FR-06 | Para una consulta válida sin coincidencias autorizadas, mostrar “No se encontraron clientes”, sin resultados ni control “Siguiente”. | Probar término inexistente y término exclusivo de clientes fuera de alcance.
FR-07 | Aplicar permiso de búsqueda y visibilidad por cliente antes de ordenar, paginar y determinar si hay más resultados. Una solicitud de un usuario sin permiso recibe una denegación genérica, sin datos de clientes. | Comparar resultados y continuación en dos perfiles con ámbitos distintos y uno sin permiso.
FR-08 | Mostrar en cada resultado el nombre. Incluir correo completo solo cuando el perfil tenga permiso de lectura de correo y el cliente pertenezca a su ámbito. Exigir permiso para buscar por correo a todos los perfiles habilitados para esta propuesta. | Comparar pantalla y respuesta del mismo resultado en perfiles con y sin permiso de lectura de correo.
FR-09 | Si falla la búsqueda, mostrar “No se pudo completar la búsqueda. Intenta de nuevo”, conservar el término y permitir reenviarlo. | Simular falla y recuperación en dos intentos.
FR-10 | Identificar el campo con “Nombre o correo” y permitir el envío con Enter y con “Buscar”. | Completar ambos flujos usando el mismo término.

## 4. Requisitos no funcionales propuestos

ID | Comportamiento verificable | Verificación
--- | --- | ---
NFR-01 | Con 100 000 clientes sintéticos, 20 usuarios concurrentes y 1 000 búsquedas válidas, incluidas consultas frecuentes, raras y sin coincidencias, el p95 será ≤ 800 ms desde el envío hasta el estado visible. | Medir con caché en régimen estable, red de 50 ms RTT y registrar configuración, mezcla de consultas y errores. Toda ejecución del lote debe terminar sin error.
NFR-02 | La interfaz permite buscar, leer resultados y avanzar de página a 360 × 800 y 1280 × 800 píxeles CSS sin desplazamiento horizontal ni controles recortados. | Comprobar en Chromium y Firefox con 21 coincidencias y un correo de longitud máxima.
NFR-03 | La respuesta de búsqueda para un perfil autorizado solo contiene, por cliente, nombre y correo condicionado por FR-08. Los metadatos se limitan a la navegación. | Inspeccionar respuestas exitosas, vacías y denegadas con datos sintéticos que incluyan teléfono, domicilio y notas internas.
NFR-04 | En escritorio, toda la operación se completa con teclado. El foco es visible y el lector de pantalla anuncia estados de éxito, cero coincidencias y error sin mover el foco automáticamente. | Ejecutar la tarea con Tab y Enter y verificar los anuncios con NVDA en Firefox.

## 5. Criterios de aceptación

### AC-01 · Coincidencia parcial y deduplicación · FR-01 a FR-03
Dado un usuario autorizado y clientes visibles “María Sol” con correo “maria@example.test” y “Elena Díaz” con correo “marketing@example.test”.
Cuando busca “  MAR  ”.
Entonces aparecen los dos clientes una sola vez cada uno.
### AC-02 · Prioridad y desempate · FR-04
Dadas cuatro coincidencias autorizadas con nombres “Ana”, “Ana López”, “Ana López” y “Mariana”, IDs 10, 20, 30 y 40, y correos sin el término.
Cuando busca “ana”.
Entonces la secuencia es 10, 20, 30, 40.
### AC-03 · Consulta vacía · FR-02
Dado el formulario de búsqueda.
Cuando se envían tres espacios.
Entonces aparece “Escribe entre 1 y 254 caracteres” y se registran cero solicitudes de búsqueda.
### AC-04 · Cero coincidencias visibles · FR-06, FR-07
Dado un usuario autorizado y un término presente únicamente en un cliente fuera de su ámbito.
Cuando envía el término.
Entonces aparece “No se encontraron clientes” y no se muestra ninguna fila ni opción de continuar.
### AC-05 · Paginación · FR-05, FR-07
Dadas 21 coincidencias visibles y 30 fuera de alcance, con el padrón fijo.
Cuando se busca el término, se avanza y se envía una consulta válida distinta.
Entonces la primera página tiene 20 filas, la segunda tiene una sin “Siguiente” y la nueva búsqueda abre en su primera página.
### AC-06 · Permisos y minimización · FR-07, FR-08, NFR-03
Dado un perfil sin permiso de búsqueda, un perfil con permiso para buscar por correo y sin permiso para leerlo, y un cliente visible para este último.
Cuando ambos buscan el correo del cliente.
Entonces el primer perfil recibe una denegación genérica y el segundo obtiene el nombre sin correo, teléfono, domicilio ni notas en la respuesta.
### AC-07 · Recuperación · FR-09
Dado un servicio que falla en el primer intento y se recupera en el segundo.
Cuando se envía el término y se reintenta.
Entonces se muestra el mensaje de error inicialmente, se conserva el término y se muestran resultados en el segundo intento.
### AC-08 · Uso por teclado · FR-10, NFR-04
Dado el formulario en escritorio con lector de pantalla.
Cuando se llega al campo con Tab y se envía con Enter un término inexistente.
Entonces el foco es visible durante la interacción y el lector anuncia “No se encontraron clientes” sin moverlo.

## 6. Casos límite

Caso | Comportamiento propuesto | Decisión pendiente
--- | --- | ---
Consulta vacía | Validar y evitar la búsqueda. | Sí, confirmar A08.
Espacios | Recortar extremos, conservar internos y tratar blanco total como vacío. | Sí, confirmar A08 y A09.
Mayúsculas y minúsculas | Casefold y NFC. Los acentos se conservan. | Sí, confirmar A09.
Caracteres especiales | Tratar “+”, “@” y otros signos como texto literal. | Sí, confirmar A10.
Sin resultados | Mostrar el estado vacío incluso si existen coincidencias fuera del ámbito. | Sí, confirmar A11 y A12.
Muchos resultados | Páginas de 20 con orden estable para datos fijos. | Sí, confirmar A07 y A14.
Límite de longitud | Aceptar 254 caracteres tras recorte y rechazar 255. | Sí, confirmar A10.
Servicio indisponible | Conservar el término y ofrecer reintento. | Sí, confirmar A11.

## 7. AI Usage Log

### Entrada 01 · Análisis de requisitos
Herramienta y modelo — Codex / GPT‑6 · 2026-12-02.
Objetivo (reconstrucción fiel) — Analizar la especificación original de Customer Search. Identificar ambigüedades, requisitos no verificables, casos límite y preguntas para el Product Owner. Separar observaciones de propuestas y evitar código.
Contribución — La IA detectó ambigüedad en el alcance de los campos, la coincidencia parcial, el orden y el volumen, así como ausencia de reglas para consultas vacías y datos sensibles.
Decisión para revisión de la estudiante — Aceptar los hallazgos que se pueden contrastar con el enunciado. Mantener abierta la semántica de coincidencia porque “partial” admite prefijo y subcadena. Documentar subcadena como propuesta comprobable.
Impacto — A01–A16, FR-01 a FR-06 y AC-01 a AC-05.

### Entrada 02 · Revisión de contradicciones y requisitos no funcionales
Herramienta y modelo — Codex / GPT‑6 · 2026-12-02.
Objetivo (reconstrucción fiel) — Revisar por segunda vez la especificación y la propuesta. Buscar interpretaciones incompatibles, cobertura insuficiente de rendimiento, privacidad, accesibilidad y estados de error. Verificar qué afirmaciones provienen del enunciado.
Contribución — La IA detectó que paginar antes de autorizar puede revelar registros, que un resultado por correo puede inferir una asociación incluso si el campo está oculto y que un único límite temporal no define el escenario de carga. Distinguió un error del servicio de un resultado vacío.
Decisión para revisión de la estudiante — Aplicar visibilidad antes de paginar y tratar la búsqueda por correo como permiso explícito. Someter a aprobación la posibilidad de inferir asociaciones mediante ese permiso. Reemplazar el tiempo aislado por percentil, volumen y concurrencia provisionales. Añadir verificación de teclado y separar estados de error y cero resultados.
Impacto — A01–A03, A11–A13, A15–A16, FR-07 a FR-10, NFR-01 a NFR-04 y AC-04 a AC-08.

La revisión y las decisiones anteriores fueron redactadas con Codex. La validación crítica personal de la estudiante y la aprobación del Product Owner quedan pendientes.
