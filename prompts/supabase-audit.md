# Supabase: Auditoría de seguridad ética (defensiva)

> Manual de prompts para auditar **tu propio proyecto Supabase** (o uno con autorización escrita).
> Complementa a [`00-template.md`](00-template.md). Este archivo está en español; los prompts funcionan igual en inglés.
> Basado en un set de prompts aportado por el autor del fork, ampliado y endurecido.

## Índice
- [0. Preparación obligatoria](#0-preparación-obligatoria)
- [Orden de ejecución](#orden-de-ejecución)
- [Prompts](#prompts)
- [Reglas permanentes para el agente](#reglas-permanentes-para-el-agente)
- [Limitaciones de este método](#limitaciones-de-este-método)

---

## 0. Preparación obligatoria

### 0.1 Entorno: nunca empieces en producción
- Usa una **rama de Supabase (branching)**, un proyecto de **staging** clonado o una **base local** (`supabase start`) con el esquema migrado y datos sintéticos.
- Si tienes que mirar producción, hazlo solo con consultas de lectura y con un rol limitado (ver 0.2).
- Crear usuarios de prueba A y B **ya es una modificación**: hazlo solo en staging/local.

### 0.2 "READ ONLY" debe ser técnico, no solo una frase en el prompt
- **MCP de Supabase:** en el servidor alojado usa los parámetros de URL `?project_ref=<ref>&read_only=true` (en el paquete npm: `--project-ref` y `--read-only`). `project_ref` limita el acceso a un solo proyecto; `read_only` ejecuta las consultas con un usuario Postgres de solo lectura y desactiva herramientas que modifican (migraciones, despliegue de funciones). Aplica solo a operaciones de base de datos, así que revisa también qué otras herramientas quedan habilitadas. Nunca lo conectes a producción con permisos de escritura.
- **SQL directo:** usa un rol dedicado de auditoría con `GRANT SELECT` sobre catálogos, sin acceso a datos de tablas de usuario, y/o inicia sesión con `SET default_transaction_read_only = on;`.
- **Sin `service_role` en el chat.** Nunca pegues ni configures la `service_role` key ni la `secret key` en el asistente.

### 0.3 Qué material le das a la IA (elige y documenta)
| Opción | Qué enviar | Riesgo |
|---|---|---|
| A. Volcado de esquema | `supabase db dump --schema-only` (sin datos) | Bajo; revisa que no haya secretos en comentarios o defaults |
| B. Catálogos | Resultado de las consultas de diagnóstico del Prompt 9 | Bajo |
| C. Código | Edge Functions y migraciones del repo | Medio; elimina secretos y `.env` antes |
| D. MCP solo lectura | Acceso directo al proyecto de staging | Medio; limita con `project_ref` y read-only |

### 0.4 Qué NO enviar a un servicio de IA externo
Claves (`anon` es pública, pero `service_role`, secret keys, JWT secret y claves OAuth **no**), `.env`, filas con datos personales, logs con tokens, dumps con datos. Si ya se enviaron por error: **rota la credencial**.

### 0.5 Punto de partida gratuito: los advisors de Supabase
Antes de usar la IA, ejecuta los **Security Advisors** (Dashboard → Advisors, la herramienta `get_advisors` del MCP, o el comando `supabase db advisors` en versiones recientes del CLI, que usa el linter `splinter`). Los flags han cambiado entre versiones del CLI (por ejemplo `--type security`, `--fail-on`, y el modo de apuntar a local/remoto): confirma con `supabase db advisors --help` en tu versión. Dan hallazgos como tablas sin RLS, vistas `SECURITY DEFINER`, `search_path` mutable y extensiones en `public`. Pega esos resultados como entrada del Prompt 1.

### 0.6 Bloque de contexto (pégalo antes de cada prompt)

```
ROL: Soy el propietario/administrador de este proyecto Supabase (o tengo autorización escrita).
PROYECTO: {nombre} | ENTORNO: {local | branch | staging | producción-solo-lectura}
VERSIÓN POSTGRES: {15|17}  | CLIENTE: {supabase-js | otro}
TABLAS/ESQUEMAS EN SCOPE: {lista}    ESQUEMAS EXPUESTOS POR LA API: {public, ...}
MÉTODOS DE AUTH ACTIVOS: {email, OAuth: ..., anónimo: sí/no, MFA: sí/no}
MATERIAL QUE TE ENTREGO: {volcado de esquema | catálogos | código | MCP read-only}
DATOS PERSONALES EN EL MATERIAL: {ninguno | enmascarados}
```

### 0.7 Contrato de salida común (pégalo después del contexto)

```
FORMATO DE SALIDA:
1. Tabla: ID | Hallazgo | Estado (CONFIRMADO / HIPÓTESIS) | Severidad | Evidencia (sin datos sensibles) | Impacto | Recomendación | Prueba de verificación
2. CONFIRMADO solo si hay evidencia en el material que te entregué. Si falta información, marca HIPÓTESIS y dime exactamente qué consulta o archivo necesitas.
3. No inventes funciones, políticas, tablas, flags ni versiones. Si no estás seguro, escribe VERIFY.
4. El SQL/código de corrección va en bloques separados, sin ejecutar nada, con efectos secundarios y plan de rollback.
5. Nunca reproduzcas valores de claves o tokens: indica solo ubicación y tipo.
```

---

## Orden de ejecución

| Fase | Prompts | Objetivo |
|---|---|---|
| 0. Preparación | sección 0 + advisors | Entorno, acceso y datos controlados |
| 1. Diagnóstico | 1, 9, 10 | Superficie de exposición |
| 2. Control de acceso | 2, 6, 7, 8 (Realtime incluido) | Aislamiento y permisos |
| 3. Aplicación | 5, 8 | API, RPC y funciones |
| 4. Simulación | 3 | Modelado de ataques (en staging) |
| 5. Testing | 11 | Automatizar verificaciones |
| 6. Corrección | 12 | Resolver hallazgos con aprobación humana |
| 7. Monitoreo | 13 | Seguridad continua |
| 8. Evaluación | 4 (informe) y 14 (evaluación) | Documentar resultados |

> Los prompts 4 y 14 necesitan que **pegues los informes** de los prompts anteriores; un chat nuevo no los recuerda.

---

## Prompts

### Prompt 1: Auditoría general (diagnóstico)

> Actúa como especialista senior en ciberseguridad, PostgreSQL y Supabase. Audita mi proyecto con el material entregado y los resultados de los Security Advisors. Revisa:
> - tablas sin RLS en esquemas expuestos y tablas con RLS activado pero **sin políticas** (acceso denegado) o con `FORCE ROW LEVEL SECURITY` ausente cuando aplique,
> - privilegios de `anon`, `authenticated` y `PUBLIC` (`GRANT` sobre tablas, secuencias y funciones; `ALTER DEFAULT PRIVILEGES`),
> - funciones `SECURITY DEFINER` (propietario, `search_path` fijo, validación de `auth.uid()`, permisos `EXECUTE` a `PUBLIC`/`anon`),
> - **vistas**: en Postgres 15+ una vista salta RLS salvo que use `security_invoker = true` (revisa también rutas de escritura a través de la vista); vistas y materialized views en esquemas expuestos,
> - esquemas expuestos por la API (`db_schemas`), extensiones en `public`, `pg_graphql` y la introspección,
> - Edge Functions (autenticación, `verify_jwt`, CORS), Storage, Realtime, Auth y JWT,
> - cualquier fuga de información sensible en nombres, comentarios o defaults.
>
> Reglas: solo lectura, sin datos personales, sin secretos. Usa el contrato de salida. Marca CONFIRMADO solo con evidencia.

### Prompt 2: Auditoría profunda de RLS

> Actúa como experto en Row Level Security de PostgreSQL y Supabase. Para cada tabla en scope evalúa SELECT, INSERT, UPDATE y DELETE y verifica:
> - aislamiento entre usuarios y entre tenants/organizaciones,
> - `WITH CHECK` presente en INSERT/UPDATE (evitar que un usuario cambie `user_id`/`tenant_id` de una fila a otro valor),
> - políticas que dependen de datos manipulables por el cliente (`user_metadata` en el JWT, parámetros, columnas editables). Usa `app_metadata`/claims firmadas o tablas de membresía,
> - uso eficiente y correcto de `(select auth.uid())` y `to authenticated`/`to anon` en cada política,
> - políticas `PERMISSIVE` que se combinan por OR y anulan restricciones; uso de `RESTRICTIVE` cuando corresponda,
> - tablas relacionadas, claves foráneas y vistas que permitan eludir el aislamiento,
> - funciones usadas por las políticas (`SECURITY DEFINER`, recursión, `search_path`),
> - comportamiento con el rol `anon` y con **usuarios de sign-in anónimo de Supabase, que usan el rol `authenticated`** y se distinguen por el claim `is_anonymous` del JWT (las políticas `to authenticated` también les aplican; añade la comprobación `is_anonymous` si no deben acceder).
>
> Genera una **matriz** (tabla x operación x rol: anon / A / B / admin) con resultado esperado y real. Escenarios con usuarios ficticios A y B, en staging o local. Entrega el SQL de pruebas y las propuestas de corrección **por separado**, sin ejecutar nada.

### Prompt 3: Modelado de amenazas

> Actúa como pentester especializado en aplicaciones Supabase. Haz un threat model **de mi proyecto en staging** para: acceso a datos de otro usuario, abuso de permisos, errores de autenticación, endpoints REST/GraphQL/Realtime expuestos, abuso de RPC, archivos privados de Storage, configuración de JWT y validaciones débiles en Edge Functions. Para cada escenario entrega: riesgo, condiciones necesarias, **prueba controlada no destructiva** (con usuarios ficticios), resultado esperado, mitigación y verificación posterior. Sin extracción masiva, persistencia, borrado ni pruebas de denegación de servicio. Incluye abuso de cuota/facturación como categoría (límites, rate limiting).

### Prompt 4: Informe de pentesting

> Con los hallazgos que te pego a continuación `{informes anteriores}`, genera un informe profesional: resumen ejecutivo, arquitectura y superficie de exposición, hallazgos confirmados, CVSS (solo con evidencia suficiente; indica el vector), riesgos de RLS/Auth/API/Storage/Realtime/Edge Functions, remediación, plan de reprueba y matriz de prioridades. Sin secretos, credenciales ni datos personales.

### Prompt 5: API y endpoints

> Audita REST (PostgREST), RPC, GraphQL (`pg_graphql`), Realtime y los endpoints de Edge Functions de mi proyecto. Comprueba: tablas, vistas y funciones expuestas, autorización por operación, validación de parámetros y filtros, funciones RPC (`EXECUTE` a `anon`/`PUBLIC`), errores verbosos, cabeceras de respuesta, CORS (orígenes, credenciales), límites de resultados (`max_rows`), protección ante abuso y **separación entre claves públicas (`anon`/publishable) y claves de servidor**. Entrega una tabla: Recurso | Riesgo | Evidencia | Recomendación | Verificación. Sin pruebas destructivas ni solicitudes masivas.

### Prompt 6: Supabase Auth

> Audita Supabase Auth: registro abierto y confirmación de correo, **inicio de sesión anónimo** habilitado, recuperación de contraseña, política de contraseñas, MFA, expiración y rotación de tokens (`jwt_expiry`, refresh token reuse), redirect URLs y Site URL permitidas, proveedores OAuth, hooks de Auth, rate limits y CAPTCHA, enumeración de usuarios por mensajes de error, gestión de roles y claims (`app_metadata` frente a `user_metadata`) y riesgos de escalamiento de privilegios. No accedas a cuentas reales ni manipules sesiones de usuarios reales.

### Prompt 7: Storage

> Audita Supabase Storage: buckets públicos y privados, políticas sobre `storage.objects` y `storage.buckets` (SELECT/INSERT/UPDATE/DELETE), aislamiento entre A y B por carpeta/prefijo (por ejemplo `(storage.foldername(name))[1] = auth.uid()::text`), políticas que permiten **listar** objetos, URLs firmadas (expiración, alcance), tipos MIME y tamaño permitidos, subida de HTML/SVG servidos desde el mismo origen, y archivos sensibles en buckets públicos. Usa usuarios ficticios en staging. No descargues archivos reales. Entrega políticas SQL sugeridas por separado.

### Prompt 8: Edge Functions y Realtime

> Actúa como experto en Deno, TypeScript y Supabase Edge Functions. Para cada función desplegada revisa: `verify_jwt`, validación del JWT y autorización por operación, validación de entradas (esquemas), manejo de errores, uso del cliente con **JWT del usuario frente a `service_role`** (que solo debe usarse tras comprobar permisos), secretos y variables de entorno, SSRF en fetch hacia URLs controladas por el usuario, CORS, dependencias y versiones fijadas, inyección y exposición de información. Además, revisa **Realtime**: autorización de canales con RLS sobre `realtime.messages`, canales públicos vs. privados, y presence/broadcast sin control. Entrega ejemplos de código corregido. No ejecutes operaciones que modifiquen datos.

### Prompt 9: PostgreSQL (consultas de diagnóstico de solo lectura)

> Actúa como DBA especializado en seguridad PostgreSQL. Entrega **consultas de solo lectura** sobre catálogos (`pg_roles`, `pg_namespace`, `pg_class`, `pg_policies`, `pg_proc`, `information_schema.role_table_grants`, `pg_extension`, `pg_default_acl`) para listar: roles y atributos (`rolbypassrls`, `rolsuper`, `rolinherit`), privilegios sobre tablas, secuencias y funciones, esquemas expuestos, funciones `SECURITY DEFINER` y su `proconfig` (`search_path`), vistas sin `security_invoker`, materialized views (no admiten `security_invoker` y no aplican RLS al leer: no las expongas en la API), extensiones y su esquema, configuración de `search_path` por rol, tablas sin RLS y políticas por tabla. Para cada problema entrega una corrección independiente con efectos secundarios y rollback. Indica qué consultas pueden ser pesadas en producción.

### Prompt 10: Secretos y claves

> Audita cómo se gestionan las credenciales de Supabase en `{repo / CI / frontend / funciones}`: exposición de `service_role` o secret keys, JWT secret, `.env` en Git y su historial (`gitleaks`, `trufflehog`), bundles de frontend y source maps, logs, CI/CD, secretos de Edge Functions, claves de proveedores OAuth y rotación. **No imprimas ningún valor.** Si detectas una exposición, indica archivo, línea, tipo de credencial y pasos de rotación e invalidación, sin reproducir el secreto. Recuerda que la clave `anon`/publishable **es pública por diseño**; su riesgo depende de RLS.

### Prompt 11: Pruebas automatizadas

> Diseña pruebas automatizadas para mi proyecto, ejecutables en **local o branch**, nunca en producción. Usa `pgTAP` con `supabase test db` y helpers comunitarios `basejump@supabase_test_helpers` (se instalan vía database.dev; `tests.rls_enabled(schema)` comprueba RLS por esquema; Supabase recomienda activarlos solo dentro de la suite de tests, no en producción), simulando roles con `set local role authenticated` y claims JWT (`request.jwt.claims`). Cubre: pruebas positivas y negativas de RLS por operación, aislamiento A/B, usuario anónimo, privilegios de roles, Storage, RPC, Auth y Edge Functions (con `deno test`). Incluye pruebas de regresión que fallen cuando aparezca una tabla nueva sin RLS o una función `SECURITY DEFINER` sin `search_path`. Datos y usuarios 100 % ficticios.

### Prompt 12: Plan de remediación

> Con los hallazgos `{informes}`, prepara un plan de remediación priorizado (crítico, alto, medio, bajo). Para cada uno: descripción, causa raíz, impacto, solución recomendada, SQL/código propuesto **como migración revisable**, riesgos y efectos secundarios (por ejemplo políticas que rompen la app), rollback y prueba de verificación. No ejecutes cambios. Solicita revisión y aprobación humana, y recomienda aplicar primero en branch/staging y luego en producción con ventana de mantenimiento.

### Prompt 13: Auditoría continua (DevSecOps)

> Diseña un pipeline de auditoría continua con Supabase CLI, GitHub Actions y PostgreSQL: levantar una base efímera, aplicar migraciones, ejecutar `supabase test db`, comprobar con consultas que **toda tabla nueva en esquemas expuestos tenga RLS**, comparar políticas y permisos contra una línea base, detectar funciones inseguras, escanear secretos (`gitleaks`), dependencias (`osv-scanner`/`npm audit`), analizar Edge Functions (`deno lint`, análisis estático) y alertar por cambios de configuración. Debe empezar en **modo diagnóstico** (solo reporta, no despliega ni corrige), usar secretos de CI con mínimo privilegio y exigir aprobación para cualquier despliegue.

### Prompt 14: Evaluación final

> Actúa como auditor independiente. Con los informes que te pego `{informes}`, entrega: nivel general de seguridad, vulnerabilidades principales, riesgos de exposición de datos, aislamiento entre usuarios, escalamiento de privilegios, autenticación, almacenamiento, infraestructura, corregidas frente a pendientes, matriz de riesgo y plan de acción priorizado. **No declares el proyecto seguro por no haber encontrado fallos.** Indica explícitamente qué no se cubrió (por ejemplo carga, ingeniería social, seguridad de la cuenta de Supabase y del equipo, configuración de red, copias de seguridad) y qué pruebas adicionales haría falta.

---

## Reglas permanentes para el agente

1. El proyecto es del usuario o existe autorización escrita.
2. Empezar en staging/local y en modo lectura; "solo lectura" se aplica técnicamente (0.2).
3. No modificar ni borrar datos, tablas, usuarios ni políticas durante el reconocimiento.
4. No cambiar RLS ni permisos automáticamente; todo cambio pasa por revisión humana.
5. No revelar credenciales ni secretos; no pedir al usuario que los pegue.
6. No extraer datos personales ni hacer extracción masiva.
7. Usar cuentas y datos ficticios para las pruebas de aislamiento.
8. Registrar evidencia reproducible; separar CONFIRMADO de HIPÓTESIS.
9. No inventar objetos, flags ni versiones; usar VERIFY cuando haya dudas.
10. Verificar cada corrección con pruebas de regresión.

## Limitaciones de este método

- Una IA solo ve lo que se le entrega: la cobertura depende del material y de que sea completo y actual.
- Hallazgos y SQL generados pueden ser incorrectos: revisarlos y probarlos en staging.
- No sustituye una auditoría profesional ni una prueba de penetración autorizada, ni cubre la seguridad de la cuenta de Supabase, del equipo o de la infraestructura fuera del proyecto.
- Las características de Supabase cambian: contrasta con la documentación oficial vigente.
