# Exportar contexto de Hermes a Claude

Skill de Bizbrain / Pandora, versión 1.0.0. Prepara memoria curada, identidad, proyectos, pendientes y procedimientos adaptados para Claude. No importa automáticamente datos ni transfiere herramientas o credenciales.

## Instalación

Descarga el repositorio con una cuenta autorizada. Pide al Hermes destino que identifique su HERMES_HOME real y el mecanismo soportado de instalación local de skills. Si se usa copia manual autorizada, crea una carpeta nueva HERMES_HOME/skills/exportar-contexto-a-claude y copia únicamente SKILL.md y references/ dentro de ella. No sobrescribas una instalación existente. Verifica que skill_view(name="exportar-contexto-a-claude") la carga. Instalar no debe ejecutar la exportación.

El empaquetado puede usar zipfile y hashlib de la biblioteca estándar de Python, sin paquetes adicionales. El agente necesita herramientas locales para leer y escribir archivos. La skill hermes-agent es una referencia relacionada y no viene incluida. Consulta la documentación vigente antes de dar comandos de instalación o importación. La disponibilidad de descargas depende de la interfaz.

## Uso sugerido

«Usa exportar-contexto-a-claude para preparar la memoria y skills de este cliente para Claude. Genera un paquete privado para revisión, sin credenciales, historiales crudos ni otros clientes. Guarda el ZIP en la carpeta local que te indique; si estás en un servidor, entrégame una descarga por el mecanismo disponible y dime qué falta para que quede en mi dispositivo. No envíes nada a Claude todavía».

## Seguridad y límites

Aquí solo se distribuyen instrucciones y referencias: no publiques aquí las exportaciones generadas. El ZIP generado no está cifrado. Guardar en un servidor no equivale a descargar al dispositivo del usuario. La skill es un procedimiento, no un exportador automático ni un respaldo completo. Publicarla no acredita pruebas en el Hermes del cliente ni en Claude.
