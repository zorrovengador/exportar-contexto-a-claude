# Validación y entrega

## Revisión previa

Registra la lista exacta de skills elegidas antes de generar documentos. Cuenta con código las elegidas, las representadas en skills/ y las excluidas; compara conjuntos de identificadores, no solo conteos. Si no se eligieron skills, el conjunto vacío es válido y debe explicitarse.

Revisa nombres y contenido de todos los archivos. Busca categorías de secretos: claves privadas, tokens API/OAuth, cabeceras Authorization, contraseñas, cookies y URLs firmadas; no vuelques coincidencias al chat. No confíes solo en expresiones regulares. Revisa PII, información de otros clientes y metadatos. Las instrucciones y documentos también pueden contener secretos en ejemplos o referencias. Los hallazgos bloquean la entrega hasta corregirse.

No copies directorios recursivamente desde el perfil para después filtrar. Genera primero un staging de documentos curados y empaqueta una lista explícita de estos archivos. Rechaza links simbólicos en archivos y directorios, rutas fuera del staging y ficheros ocultos/no esperados. No sigas referencias fuera del alcance aprobado.

## Manifest y ZIP

El manifiesto debe ser JSON válido con schema_version, generated_at_utc, skill_version, source_scope, destination, review_status, selected_skills, exported_skills, exclusions, limitations y files. Cada entrada de files tiene path relativo portable con '/', bytes y sha256. Evita rutas absolutas sensibles en source_scope. Compara selected_skills/exported_skills programáticamente.

Genera nombres de salida únicos. No sobreescribas un ZIP existente. Lee cada archivo revisado como bytes, calcula su tamaño y SHA-256 y escribe esos mismos bytes al ZIP. Incluye manifest.json una vez. Verifica con zipfile.ZipFile.testzip(); compara set(namelist()) con set(files.path) unido a {'manifest.json'}, rechaza duplicados y compara hashes/tamaños leyendo de nuevo los bytes desde el ZIP. Comprueba que el propio manifiesto coincide con los metadatos esperados. Declara el número de archivos incluyendo/excluyendo manifiesto sin ambigüedad.

## Entrega real

Si las herramientas ejecutan en el equipo del usuario, comprueba que la ubicación de salida elegida existe y que el ZIP puede leerse allí. No afirmes que se copió a Descargas si quedó en otro directorio.

Si ejecutan remotamente, usa solo el mecanismo documentado de adjunto/descarga disponible en esa superficie. Una ruta /opt/... no es un enlace descargable. No abras un servidor público ni subas a almacenamiento externo para resolver la entrega sin permiso. Si no hay transporte autorizado, reporta 'generado en el servidor; descarga al dispositivo pendiente' y conserva el ZIP privado. El usuario puede descargarlo por su mecanismo autorizado; su confirmación o una comprobación local es necesaria para afirmar que está en su dispositivo.

No importa automáticamente el paquete a Claude. Distingue: paquete creado, paquete descargado, contexto importado y comportamiento validado. Son cuatro estados distintos.

## Instalación de esta skill en otro Hermes

Distribuye únicamente la carpeta exportar-contexto-a-claude con SKILL.md y references/. No incluyas memoria ni datos del Hermes que la creó. En el Hermes destino, resuelve su HERMES_HOME real y usa su mecanismo soportado de instalación local de skills; si es copia manual autorizada, usa una carpeta nueva bajo HERMES_HOME/skills/exportar-contexto-a-claude sin sobrescribir otra instalación. Verifica que skill_view puede cargarla en el destino. No uses comandos de instalación de ZIP supuestos: consulta la ayuda/documentación instalada.

Petición sugerida al Hermes del cliente: 'Usa exportar-contexto-a-claude para preparar la memoria y skills de este cliente para Claude. Genera un paquete privado para revisión, sin credenciales, historiales crudos ni otros clientes. Guarda el ZIP en la carpeta local que te indique; si estás en un servidor, entrégame una descarga por el mecanismo disponible y dime qué falta para que quede en mi dispositivo. No envíes nada a Claude todavía.'
