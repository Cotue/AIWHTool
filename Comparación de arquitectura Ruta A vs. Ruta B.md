**Comparación de arquitectura: Ruta A vs. Ruta B**  
Con la incorporación del modo de entrenamiento o modo sombra de 15 días, tenemos una definición mucho más completa del producto. Ahora las dos arquitecturas deben contemplar no solamente la atención automática, sino también la capacidad de observar conversaciones, analizar cómo trabaja el personal y proponer configuraciones antes de permitir que la IA responda a los clientes.  
Primero, mantendría las decisiones que ya habíamos tomado:  
* Una sola API centralizada de inteligencia artificial para todas las empresas.  
* Cada empresa tendrá su propia configuración, historial, memoria y consumo.  
* El consumo de IA se medirá individualmente por empresa mediante tenant_id.  
* No habrá conexiones a los sistemas internos ni bases de datos privadas de los clientes.  
* Las empresas podrán configurar y administrar sus agentes sin depender de ustedes.  
* Ustedes desarrollarán las herramientas disponibles en la plataforma.  
* El modo sombra permitirá analizar conversaciones sin que la IA intervenga en ellas.  
La diferencia entre las rutas sigue siendo principalmente quién administra la infraestructura y cuánto control técnico quieren asumir.  
**1. Ruta A: arquitectura administrada**  
Recomendada para comenzar  
La Ruta A utiliza servicios administrados por proveedores externos. Ustedes se concentran en desarrollar la plataforma y no necesitan administrar un servidor completo.  
**Arquitectura tecnológica**  
**Ruta A — Servicios administrados**  
Cliente  
WhatsApp Business  
WhatsApp Cloud API  
Recepción y envío de mensajes  
Backend — TypeScript  
Next.js API / servicios de aplicación  
Motor de atención  
Motor IA  
Memoria  
Toolbox  
Infraestructura de procesamiento  
Worker  
Procesamiento continuo  
Cola  
Tareas pendientes  
Análisis de conversaciones, resúmenes, modo sombra e informes.  
Base de datos — Supabase PostgreSQL  
PostgreSQL  
pgvector  
Empresas, usuarios, configuraciones, conversaciones, documentos, memoria y analítica.  
El panel web se comunica con el backend y permite administrar la configuración de cada empresa.  
**Tecnologías propuestas**  

| Componente | Tecnología | Función |
| ------------------ | ------------------------------------------- | ------------------------- |
| Frontend | React + Next.js | Panel empresarial |
| Lenguaje | TypeScript | Desarrollo general |
| Backend | Next.js API / servicios TS | Lógica de negocio |
| Base de datos | Supabase PostgreSQL | Almacenamiento |
| ORM | Prisma | Consultas y migraciones |
| Memoria semántica | pgvector | Recuperación contextual |
| Autenticación | Supabase Auth | Usuarios y sesiones |
| Seguridad de datos | PostgreSQL RLS | Separación entre empresas |
| Procesamiento | Worker en Render | Tareas en segundo plano |
| Cola | Redis administrado o alternativa gestionada | Procesamiento de tareas |
| Constructor visual | React Flow | Flujos de atención |
| Hosting web | Vercel | Publicación del panel |
| Repositorio | GitHub | Control de versiones |
  
Una precisión importante: no pondría todo el procesamiento dentro de Vercel. El análisis de conversaciones, los informes y las tareas prolongadas del modo sombra necesitan un worker independiente que pueda trabajar continuamente.  
**¿Cómo funcionaría el modo sombra en esta arquitectura?**  
Modo sombra  
Sin intervención  
**15 días**  
Periodo configurable de observación inicial.  
* El cliente escribe por WhatsApp.  
* El operador humano responde normalmente.  
* La plataforma guarda la conversación y la identifica.  
* El worker analiza el contenido, las preguntas y las respuestas humanas.  
* La IA genera sugerencias de respuestas, patrones y reglas potenciales.  
* La empresa revisa y aprueba lo que quiere incorporar a su agente.  
Regla de seguridad: durante el modo sombra, la IA no tiene permiso de enviar mensajes a los clientes. El bloqueo debe existir en el backend, no solamente en la configuración visual.  
**Ventajas de Ruta A**  
* Menor complejidad de infraestructura.  
* Desarrollo inicial más rápido.  
* No necesitan administrar servidores Linux.  
* Autenticación, base de datos y alojamiento con servicios administrados.  
* Más tiempo disponible para desarrollar las funcionalidades del producto.  
* Escalabilidad relativamente sencilla al principio.  
**Desventajas**  
* Dependencia de proveedores externos.  
* Costos que pueden aumentar conforme crezcan las empresas y conversaciones.  
* Menor control sobre ciertos componentes de infraestructura.  
* Algunas limitaciones de los servicios administrados.  
* La distribución de servicios entre proveedores requiere una buena gestión de credenciales y configuración.  
**2. Ruta B: infraestructura propia mediante VPS**  
En esta alternativa ustedes administran un servidor virtual privado. Instalan y mantienen directamente los servicios necesarios para que funcione la plataforma.  
Es una arquitectura más controlable, pero también exige más conocimientos de infraestructura.  
**Arquitectura tecnológica**  
**Ruta B — Servidor propio**  
Cliente  
WhatsApp Business  
WhatsApp Cloud API  
Webhooks y mensajería  
VPS — Ubuntu Server  
Docker Compose  
Next.js  
Frontend  
NestJS  
Backend  
Worker  
Análisis y tareas  
BullMQ  
Colas de trabajo  
PostgreSQL  
Datos principales  
Redis  
Colas y caché  
Caddy  
Proxy inverso y certificados HTTPS  
El VPS contiene los servicios de aplicación y almacenamiento. La IA sigue consumiéndose mediante una API externa centralizada.  
**Tecnologías propuestas**  

| Componente | Tecnología | Función |
| ------------------ | ---------------------------------- | ------------------------------ |
| Sistema operativo | Ubuntu Server | Servidor |
| Contenedores | Docker | Aislamiento de servicios |
| Orquestación | Docker Compose | Administración de contenedores |
| Frontend | React + Next.js | Panel empresarial |
| Backend | NestJS | Lógica de negocio y API |
| Lenguaje | TypeScript | Desarrollo |
| Base de datos | PostgreSQL | Datos |
| ORM | Prisma | Consultas y migraciones |
| Memoria semántica | pgvector | Recuperación contextual |
| Autenticación | NestJS + solución de autenticación | Gestión de usuarios |
| Colas | Redis + BullMQ | Tareas asíncronas |
| Proxy inverso | Caddy | HTTPS y enrutamiento |
| Constructor visual | React Flow | Automatizaciones |
| Repositorio | GitHub | Control de versiones |
  
En esta ruta, el backend se encuentra separado del frontend. NestJS administra las operaciones, mientras que los workers procesan las tareas que no necesitan ejecutarse inmediatamente.  
**¿Cómo funcionaría el modo sombra?**  
El comportamiento funcional sería exactamente el mismo que en Ruta A.  
La diferencia es que ustedes administrarían directamente:  
* El worker que analiza las conversaciones.  
* Redis y BullMQ para distribuir las tareas.  
* PostgreSQL y pgvector.  
* Los servicios que generan informes.  
* Los mecanismos de monitoreo y recuperación.  
Por ejemplo, podrían tener diferentes colas:  

| Cola                  | Responsabilidad                        |
| --------------------- | -------------------------------------- |
| incoming_messages     | Procesar mensajes entrantes            |
| shadow_analysis       | Analizar conversaciones en modo sombra |
| conversation_summary  | Generar resúmenes                      |
| knowledge_suggestions | Crear sugerencias de conocimiento      |
| reports               | Generar informes                       |
  
Esto permite controlar el procesamiento y administrar los recursos del servidor con mayor libertad.  
**Ventajas de Ruta B**  
* Control completo de la infraestructura.  
* Mayor libertad para configurar los servicios.  
* Posibilidad de optimizar recursos conforme crezca el producto.  
* Menor dependencia de proveedores de hosting administrado.  
* Mayor flexibilidad para implementar funcionalidades técnicas especializadas.  
**Desventajas**  
* Necesitan administrar el servidor.  
* Deben configurar y mantener seguridad, firewall y actualizaciones.  
* Responsabilidad directa sobre backups y recuperación.  
* Deben monitorear disponibilidad, memoria, CPU y almacenamiento.  
* Una caída del servidor puede afectar todos los componentes alojados en él.  
* Mayor tiempo inicial dedicado a DevOps.  
**3. Comparación directa**  

| Característica | Ruta A | Ruta B |
| -------------------------- | --------------------- | ---------------------------- |
| Infraestructura | Administrada | Propia |
| Complejidad inicial | Baja-media | Media-alta |
| Velocidad de desarrollo | Mayor | Menor |
| Control técnico | Parcial | Alto |
| Mantenimiento | Menor | Mayor |
| Escalabilidad | Servicios gestionados | Configuración propia |
| Dependencia de proveedores | Mayor | Menor en hosting |
| Control de base de datos | Alto a nivel lógico | Alto a nivel infraestructura |
| Modo sombra | Sí | Sí |
| Memoria de conversaciones | Sí | Sí |
| Informes | Sí | Sí |
| Multiempresa | Sí | Sí |
| Costos de DevOps | Menores | Mayores |
  
Importante: ambas rutas pueden implementar exactamente las mismas funcionalidades. La arquitectura no determina qué tan inteligente será la IA, sino cómo se desarrolla, ejecuta y mantiene la plataforma.  
**4. Diseño de la base de datos**  
Esta parte debe mantenerse prácticamente igual en ambas rutas. La base de datos será PostgreSQL y podremos utilizar pgvector para la recuperación semántica.  
Propongo las siguientes entidades principales:  

| Tabla | Responsabilidad |
| ---------------------- | --------------------------------------------------- |
| tenants | Empresas registradas |
| users | Usuarios de la plataforma |
| tenant_members | Relación entre usuarios y empresas |
| agents | Agentes de IA de cada empresa |
| agent_settings | Personalidad, reglas y nivel de intervención |
| knowledge_base | Información empresarial aprobada |
| knowledge_documents | Documentos y contenido de referencia |
| tools | Catálogo de herramientas disponibles |
| tenant_tools | Herramientas habilitadas y configuradas por empresa |
| conversations | Conversaciones de clientes |
| messages | Mensajes de IA, clientes y operadores |
| customers | Identificadores y datos de clientes |
| conversation_summaries | Resúmenes y contexto acumulado |
| shadow_sessions | Periodos de entrenamiento en modo sombra |
| shadow_insights | Patrones y sugerencias obtenidos |
| agent_evaluations | Evaluaciones del desempeño de la IA |
| operator_metrics | Indicadores de atención humana |
| ai_usage | Consumo de tokens y costos por empresa |
| audit_logs | Registro de cambios y acciones importantes |
  
**Una consideración importante sobre el modo sombra**  
No guardaría todo lo aprendido directamente en la configuración del agente.  
Separaría tres elementos:  
* Observaciones: lo que la IA identifica en las conversaciones.  
* Sugerencias: respuestas, reglas o patrones que propone.  
* Conocimiento aprobado: información que la empresa acepta y que puede utilizar el agente.  
Así evitamos que la IA convierta una respuesta equivocada de un empleado en una regla empresarial.  
También agregaría campos como tenant_id, created_at, approved_by y status donde correspondan, para mantener trazabilidad y aislamiento.  
**5. Arquitectura del motor de inteligencia artificial**  
Este componente sería prácticamente idéntico en ambas rutas.  
La IA centralizada tendría diferentes responsabilidades:  
Motor central de IA  
1. Identificación de empresa  
Recupera la configuración correspondiente al tenant_id.  
2. Interpretación  
Identifica la intención, el contexto y el tipo de consulta.  
3. Evaluación de intervención  
Determina si puede responder, si necesita información adicional o si debe transferir a un operador.  
Responder  
IA activa  
Utiliza contexto y herramientas autorizadas.  
Observar  
Modo sombra  
Analiza, pero no envía respuestas.  
4. Registro y evaluación  
Guarda las interacciones, actualiza el contexto y registra el consumo.  
La API de IA será centralizada, pero cada empresa tendrá configuraciones y presupuestos independientes. No necesitan crear un modelo distinto para cada cliente.  
Una aclaración técnica: el modo sombra no significa necesariamente entrenar un modelo mediante fine-tuning. En el MVP, lo adecuado es utilizar análisis de conversaciones, extracción de patrones, recuperación de contexto y generación de sugerencias. Es más controlable, económico y fácil de corregir.  
**6. Seguridad y aislamiento multiempresa**  
Este punto es obligatorio para ambas rutas.  
Cada empresa tendrá su espacio lógico independiente.  
* Todas las entidades empresariales deben estar asociadas a un tenant_id.  
* El backend verificará permisos en cada operación.  
* PostgreSQL RLS proporcionará una segunda capa de protección.  
* Los operadores solamente podrán acceder a las conversaciones autorizadas.  
* Las credenciales y secretos se almacenarán de forma segura.  
* Los webhooks deberán validarse.  
* Se implementarán backups y auditoría.  
* El modo sombra no podrá enviar mensajes sin autorización explícita.  
Además, al trabajar con conversaciones de clientes y empleados en Costa Rica, deberán considerar la Ley 8968 y definir las condiciones de tratamiento, conservación y acceso a datos personales.  
En Ruta B, ustedes asumirán directamente más responsabilidades sobre seguridad de infraestructura y recuperación. En Ruta A, parte de esas responsabilidades se delegan al proveedor, pero la seguridad de la aplicación sigue siendo responsabilidad de ustedes.  
**7. Tiempo estimado de desarrollo**  
Considerando dos desarrolladores trabajando aproximadamente cuatro o cinco horas diarias cada uno, mantendría estas estimaciones como objetivos de planificación, no como garantías.  

| Etapa                            | Ruta A   | Ruta B      |
| -------------------------------- | -------- | ----------- |
| Infraestructura y configuración  | 3–5 días | 1–2 semanas |
| Autenticación y multiempresa     | 4–6 días | 4–6 días    |
| WhatsApp y mensajería            | 4–6 días | 4–6 días    |
| Motor de IA                      | 5–7 días | 5–7 días    |
| Configuración empresarial        | 4–6 días | 4–6 días    |
| Memoria e historial              | 4–6 días | 4–6 días    |
| Modo sombra                      | 4–6 días | 4–6 días    |
| Transferencia e informes básicos | 3–5 días | 3–5 días    |
| Pruebas y correcciones           | 5–8 días | 5–8 días    |
  
Ruta A  
**5–8**  
semanas  
Objetivo inicial: 6 semanas.  
Ruta B  
**6–10**  
semanas  
Objetivo inicial: 8 semanas.  
El modo sombra agrega trabajo, pero no requiere una arquitectura completamente nueva: utiliza el mismo historial, los workers y el motor de IA. Estas estimaciones contemplan una primera versión funcional para una empresa piloto, no un SaaS comercial terminado con todas las funcionalidades avanzadas.  
**8. Costos y presupuesto inicial**  
Tomando en cuenta el presupuesto inicial que habíamos establecido, aproximadamente $500, hay una diferencia importante.  

| Gasto | Ruta A | Ruta B |
| ------------- | ------------------------------------------ | --------------------------------------------- |
| Hosting web | Vercel | VPS |
| Base de datos | Supabase | PostgreSQL propio |
| Procesamiento | Worker administrado | Worker propio |
| Colas | Redis administrado o alternativa | Redis propio |
| Backups | Servicio administrado más respaldo externo | Configuración propia y almacenamiento externo |
| IA | API centralizada | API centralizada |
| WhatsApp | API oficial | API oficial |
  
No daría un costo mensual definitivo sin conocer el volumen de mensajes, tamaño de conversaciones, consumo de tokens y requisitos de disponibilidad.  
En ambas rutas deben controlar especialmente el costo de análisis del modo sombra: analizar cada mensaje individualmente puede resultar caro. Es mejor agrupar conversaciones, generar resúmenes y analizar patrones por lotes cuando sea posible.  
**9. Mi recomendación**  
Elegiría Ruta A  
Para el estado actual del proyecto, me inclinaría claramente por Ruta A.  
Las razones son:  
* Son dos desarrolladores y el tiempo de desarrollo es limitado.  
* El presupuesto inicial es reducido.  
* La complejidad principal está en el producto, no en administrar servidores.  
* El modo sombra, la memoria y el motor de IA ya representan suficiente trabajo.  
* Necesitan validar primero que las empresas realmente quieran utilizar y pagar por este servicio.  
La decisión no significa que quedarán atados permanentemente a Ruta A.  
Para evitar dependencia innecesaria, desarrollaría con estas reglas:  
* PostgreSQL estándar como base principal.  
* Prisma y migraciones versionadas.  
* Backend separado conceptualmente de la interfaz.  
* Worker independiente del frontend.  
* Docker para facilitar futuras migraciones.  
* API de IA desacoplada mediante un servicio interno.  
* Almacenamiento y procesamiento diseñados para poder cambiar de proveedor.  
Así podrían migrar a un VPS propio cuando el volumen de empresas y el costo de infraestructura lo justifiquen.  
**10. Alcance que construiría primero**  
No intentaría desarrollar todo el producto simultáneamente. Lo dividiría en tres etapas.  
Etapa 1 — MVP  
Prioridad máxima  
* Registro y administración multiempresa.  
* Configuración de identidad y contexto.  
* Integración con WhatsApp.  
* Motor de IA con niveles de intervención.  
* Respuestas rápidas mediante toolbox.  
* Historial de conversaciones.  
* Transferencia a operadores.  
* Modo sombra configurable.  
* Resúmenes básicos.  
* Control del consumo por empresa.  
Etapa 2 — Inteligencia operativa  
* Memoria entre conversaciones.  
* Análisis de patrones de atención.  
* Sugerencias de respuestas.  
* Aprobación de conocimiento empresarial.  
* Informes de desempeño.  
* Panel de analítica.  
Etapa 3 — Personalización avanzada  
* Constructor visual de flujos.  
* Herramientas configurables más avanzadas.  
* Personalización profunda del comportamiento.  
* Evaluaciones y optimización de respuestas.  
* Automatizaciones adicionales.  
**Decisiones que dejaría establecidas**  

| Decisión               | Definición                           |
| ---------------------- | ------------------------------------ |
| Arquitectura inicial   | Ruta A                               |
| Backend                | TypeScript                           |
| Frontend               | React + Next.js                      |
| Base de datos          | PostgreSQL                           |
| ORM                    | Prisma                               |
| Memoria semántica      | pgvector                             |
| Autenticación          | Supabase Auth                        |
| Infraestructura        | Servicios administrados              |
| Procesamiento          | Worker independiente                 |
| IA                     | Proveedor centralizado               |
| Comunicación           | WhatsApp Business API                |
| Constructor visual     | React Flow                           |
| Multiempresa           | tenant_id + RLS                      |
| Entrenamiento inicial  | Modo sombra de 15 días, configurable |
| Integraciones privadas | Fuera del alcance inicial            |
  
Mi conclusión: ambas rutas son técnicamente viables y soportan el producto completo. La Ruta A les permite concentrarse en construir y validar el negocio; la Ruta B les ofrece mayor control, pero implica asumir responsabilidades operativas que no parecen prioritarias todavía.  
El siguiente paso lógico sería convertir esta comparación en una arquitectura técnica de desarrollo: definir los servicios, sus responsabilidades, las relaciones entre las tablas, los endpoints y la estructura de carpetas del proyecto.  
