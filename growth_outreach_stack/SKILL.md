# Growth Outreach Stack

## Identificar la fuente antes de usarla

- Trata PostStack, OpenPost, Postiz, TartGram y Open Social como aplicaciones self-hosted de publicación y automatización, no como skills listas para instalar.

- Trata OutreachKit como una herramienta de automatización de DMs y descarta sus partes de scraping y de envío masivo por ir contra las reglas del usuario y contra los términos de las plataformas.

- Usa solo los patrones de trabajo de esos repos y ejecuta el trabajo real con los conectores ya conectados de Facebook, Instagram, Threads y Gmail.

- No clones, instales, compiles ni corras código de esos repos sin una autorización nueva y específica del usuario que nombre el repo y la instalación.

## Mapear cada repo a una función

- Usa el patrón de PostStack para inbox unificado, reglas de auto respuesta con aprobación humana, secuencias con tiempos y CRM de contactos con etiquetas.

- Usa el patrón de OpenPost para calendario y colas de publicación, adaptar un mismo post a cada plataforma, workflows que convierten una fuente en borradores y analítica con reutilización de posts que funcionaron.

- Usa el patrón de Postiz para programación multiplataforma, calendario, cross posting y analítica, y prefiere su versión cloud o su API sobre una instalación propia cuando el usuario quiera esa herramienta.

- Usa el patrón de TartGram para automatización de Instagram solo con APIs oficiales de Meta, sin contraseñas, cookies de sesión ni scraping, con respuestas por palabra clave en comentarios y DMs.

- Usa el patrón de Open Social para borradores con vista previa, publicación deshabilitada por defecto, claves de agente con permisos acotados y registros que distinguen programado, publicando, publicado y fallido.

- Usa de OutreachKit solo las ideas de variables de personalización, límites diarios conservadores y registro de actividad, aplicadas a mensajes individuales aprobados y nunca a campañas masivas.

## Hacer prospección y networking

- Busca publicaciones, comunidades y conversaciones públicas de marketing, negocios, emprendimientos, contenido, redes y tecnología en Facebook, y cuentas y contenido con buena interacción en Instagram.

- Registra cada oportunidad con quién es, qué necesidad concreta muestra, por qué encaja con los servicios del usuario y qué interacción genuina se sugiere.

- Prepara un comentario o mensaje único para cada oportunidad y espera la aprobación del usuario antes de enviarlo o publicarlo.

- Prioriza relaciones a largo plazo con emprendedores, agencias, creadores, marcas y empresas en crecimiento sobre contactos de venta inmediata.

## Planificar y programar contenido

- Arma el plan semanal con pilares de contenido y una adaptación por plataforma antes de redactar las piezas finales.

- Entrega cada pieza como borrador con texto, formato, gancho y llamada a la acción, y prográmala o publícala solo después de que el usuario apruebe el texto y el material exactos.

- Reutiliza los posts con mejor rendimiento como base de nuevas piezas y registra qué se reutilizó y con qué resultado.

## Medir y reportar

- Cierra cada jornada con un reporte que liste oportunidades, potenciales clientes, contactos, interacciones sugeridas o realizadas, contenido preparado, empleos encontrados, postulaciones y próximas acciones.

- Mide respuestas, conversaciones iniciadas, reuniones o consultas y ventas, no solo alcance o cantidad de mensajes.

- Ajusta la selección de fuentes, temas y horarios según lo que el reporte muestra que funciona.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for public posts, communities, Pages and Marketplace research and approved publishing.

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for accounts, posts, comments and approved publishing.

- [Threads](/opt/hatch/connectors/threads/CONNECTOR.md) for profiles, posts and conversation opportunities.

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for leads, job replies and follow ups that arrive by email.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [PostStack](https://github.com/jurczykpawel/poststack) for the inbox, auto reply, drip sequence and contacts CRM pattern. Read it as reference only unless the user authorizes an install.

- [OpenPost](https://github.com/getopenpost/openpost) for the calendar, queue, workflow and analytics pattern and for its agent skill and MCP references.

- [Postiz](https://github.com/gitroomhq/postiz-app) for the multi platform scheduling and analytics pattern.

- [TartGram](https://github.com/farshad-zamani/tartgram) for official Meta API Instagram automation patterns.

- [Open Social](https://github.com/djsnabu/open-social) for scoped agent keys, draft preview and idempotent publishing patterns.

- [OutreachKit](https://github.com/ShahabAhmed01/OutreachKit) for personalization variables and activity logging only, with its scraping and bulk DM features excluded.
