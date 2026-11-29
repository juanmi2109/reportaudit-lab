# Laboratorio 1 — Bitácora de auditoría de la cadena de suministro

- **Autor/a:** Juan Miguel Hernández Romero
- **Repositorio:** https://github.com/juanmi2109/reportaudit-lab
- **Sistema operativo y versión de Python usados:** Ubuntu 24.04 (WSL2), Python 3.12.3

> Completa cada sección en el momento en que la guía te lo pide, no al final.
> Una bitácora escrita "de memoria" al terminar no sirve como evidencia.

---

## Parte B — Auditoría manual (antes de usar ninguna herramienta)

| # | Función | Línea | Qué sospechas | Dato de entrada (*source*) | Destino peligroso (*sink*) |
|---|---|---|---|---|---|
| 1 | Global |22|Credenciales y claves API escritas en código fuente|SMTP_PASSWORD|Asignación en memoria accesible|
| 2 | hash_password_legacy|57|Criptografía débil|password|hashlib.md5()|
| 3 | buscar_reportes_cliente | 42 (ejecución SQL) | Inyección SQL | nombre_cliente | cursor.execute |
| 4 | convertir_a_pdf | No verificada | Inyección de comandos | nombre_archivo | os.system |
| 5 | cargar_configuracion | No verificada | Carga YAML insegura | contenido YAML | yaml.load |

Las filas 3–5 se reconstruyen a partir del código original y la auditoría posterior; no constituyen hallazgos manuales registrados antes de usar herramientas.

**Impacto en el negocio:** para cada sospecha, explica en una frase qué
consecuencia tendría para ReportAudit y sus clientes si fuera real (qué datos,
qué sistema o qué credencial quedarían expuestos).

1. Exposición de claves API y credenciales de correo SMTP en el repositorio público
2. MD5 sin sal facilita la recuperación de contraseñas débiles.
3. Riesgo de acceso indebido a reportes de clientes.
4. Riesgo de ejecución no autorizada de procesos.
5. Riesgo de procesamiento inseguro de configuraciones.
---

## Matriz de detección (se completa a lo largo del laboratorio)

Marca ✓ (lo detectó, anota la regla) o ✗ (no lo detectó) en cada columna cuando
llegues a la parte correspondiente.

| Hallazgo | Manual (B) | SonarQube for IDE sin conexión (D) | SonarQube for IDE en Connected Mode (E) | SonarQube Cloud (F) | CodeQL (F) | Semgrep (G) | Trivy (L) |
|---|---|---|---|---|---|---|---|
| H1 Inyección SQL en `buscar_reportes_cliente` | Sin registro inicial | No verificado | No verificado | No verificado | No verificado | No verificado | n/a |
| H2 Inyección de comandos en `convertir_a_pdf` | Sin registro inicial | No verificado | No verificado | No verificado | No verificado | No verificado | n/a |
| H3 Deserialización YAML insegura en `cargar_configuracion` | Sin registro inicial | No verificado | No verificado | No verificado | No verificado | No verificado | n/a |
| H4 Hash MD5 en `hash_password_legacy` | ✓ (auditoría manual) | No verificado | No verificado | No verificado | No verificado | No verificado | n/a |
| H5 Clave de API escrita en el código | ✓ (auditoría manual) | No verificado | No verificado | No verificado | No verificado | No verificado | ✗ |
| H6 Contraseña SMTP escrita en el código | ✓ (auditoría manual) | No verificado | No verificado | No verificado | No verificado | No verificado | ✗ |

**Conclusión de la matriz** (Parte L): Trivy no reportó los secretos identificados manualmente. No puede garantizarse la ausencia de riesgos con una sola herramienta; SAST, SCA, análisis de secretos y revisión manual se complementan. Queda pendiente recuperar los resultados individuales de las herramientas anteriores para completar la matriz.


## Parte I — Dependabot

Se ha configurado Dependabot para los ecosistemas pip y GitHub Actions, activando las alertas de seguridad y las actualizaciones agrupadas.

**Resultados obtenidos:**

- Componentes identificados en el grafo de dependencias: 13.
- Dependencias directas de Python: 2.
- Dependencias transitivas declaradas: 7.
- Alertas abiertas de Dependabot en la primera consulta: 0.
- Alertas cerradas de Dependabot en la primera consulta: 0.
- Pull Request automático: #18.
- Actualización propuesta: actions/checkout de la versión 6 a la 7.
- Comprobaciones del pipeline: 5/5 superadas.

**Incidencia:**

Dependabot reconoce las dependencias de Python, pero no muestra alertas de seguridad. Se ha comprobado el archivo dependabot.yml, el grafo de dependencias y las reglas de clasificación automática. También se ha consultado la API de GitHub sin obtener alertas.

Grype y Trivy detectaron 13 vulnerabilidades cada uno. Posteriormente Dependabot mostró también 13 alertas (7 de Werkzeug, 5 de Jinja2 y 1 de Flask). El PR de seguridad #20 se fusionó; en la última comprobación hay 0 alertas abiertas y 13 cerradas. La causa del retraso inicial no se ha determinado. El Issue #4 está cerrado; el PR #18 no se ha fusionado.

---


---

## Parte J — Instalación de herramientas

Syft 1.52.0, Grype 0.119.0 y Trivy 0.74.0 instalados con comprobación SHA-256 satisfactoria (documento de capturas, p. 23).

---

## Parte K — SBOM: el iceberg medido

| Dato | Valor |
|---|---|
| Dependencias directas (`requirements.in`) | 2: Flask y PyYAML |
| Componentes Python en el SBOM | 9 |
| Otros componentes que aparezcan en el SBOM (si los hay) y de dónde salen | 4 GitHub Actions procedentes del workflow de seguridad |
| Formato y versión de especificación del SBOM (`bomFormat`, `specVersion`) | CycloneDX 1.7 |

Syft ha catalogado 13 paquetes: 9 de Python y 4 de GitHub Actions. El documento JSON contiene 15 entradas en su lista de componentes.

El inventario demuestra que, aunque el proyecto declara únicamente dos dependencias directas de Python, también incorpora siete dependencias transitivas

Evidencia: [sbom.cyclonedx.json](evidencias/sbom.cyclonedx.json).
---

## Parte K — Triage de vulnerabilidades de dependencias (Grype)

| Paquete | Versión | ¿Directa o transitiva? (usa `# via`) | CVE / GHSA | Severidad | Corregida en | ¿Explotable en ReportAudit? ¿Por qué? | Decisión |
|---|---|---|---|---|---|---|---|
| Werkzeug | 3.0.1 | Transitiva | GHSA-2g68-c3qc-8985 / CVE-2024-34069 | High | 3.0.3 | No en el modo de ejecución previsto: `app/servicio.py` arranca con `debug=False`, por lo que el depurador interactivo está desactivado. | Actualizar y documentar mediante VEX |
| Werkzeug | 3.0.1 | Transitiva | GHSA-q34m-jh98-gwm2 | Medium | 3.0.6 | Pendiente de evaluar | Actualizar |
| Werkzeug | 3.0.1 | Transitiva | GHSA-f9vj-2wh5-fj8j | Medium | 3.0.6 | Pendiente de evaluar | Actualizar |
| Jinja2 | 3.1.2 | Transitiva | GHSA-h5c8-rqwp-cp95 | Medium | 3.1.3 | Pendiente de evaluar | Actualizar |
| Jinja2 | 3.1.2 | Transitiva | GHSA-h75v-3vvj-5mfj | Medium | 3.1.4 | Pendiente de evaluar | Actualizar |
| Werkzeug | 3.0.1 | Transitiva | GHSA-hgf8-39gv-g3f2 | Medium | 3.1.4 | Pendiente de evaluar | Actualizar |
| Werkzeug | 3.0.1 | Transitiva | GHSA-29vq-49wr-vm6x | Medium | 3.1.6 | Pendiente de evaluar | Actualizar |
| Jinja2 | 3.1.2 | Transitiva | GHSA-q2x7-8rv6-6q7h | Medium | 3.1.5 | Pendiente de evaluar | Actualizar |
| Werkzeug | 3.0.1 | Transitiva | GHSA-87hc-h4r5-73f7 | Medium | 3.1.5 | Pendiente de evaluar | Actualizar |
| Jinja2 | 3.1.2 | Transitiva | GHSA-cpwx-vrp4-4pq7 | Medium | 3.1.6 | Pendiente de evaluar | Actualizar |
| Werkzeug | 3.0.1 | Transitiva | GHSA-g6x2-hccm-hh4m | Medium | 3.1.9 | Pendiente de evaluar | Actualizar |
| Jinja2 | 3.1.2 | Transitiva | GHSA-gmj6-6f8f-6699 | Medium | 3.1.5 | Pendiente de evaluar | Actualizar |
| Flask | 3.0.0 | Directa | GHSA-68rp-wp8r-4726 | Low | 3.1.3 | Pendiente de evaluar | Actualizar |

**Comparación con Dependabot (Parte I):**

Grype ha detectado 13 vulnerabilidades: una de severidad alta, once de severidad media y una de severidad baja. Dependabot no mostró alertas durante la revisión inicial; posteriormente mostró 13.

Inicialmente los resultados no coincidían; posteriormente coincidieron en número, paquetes y distribución por severidad. La causa exacta del retraso no se ha determinado.

Todas las vulnerabilidades detectadas disponen de una versión corregida.

Evidencia: [grype-antes.txt](evidencias/grype-antes.txt).

**Documento VEX (K.4):** [reportaudit.openvex.json](evidencias/reportaudit.openvex.json).

Se ha documentado CVE-2024-34069 (Werkzeug 3.0.1) con el estado `not_affected` y la justificación `vulnerable_code_not_in_execute_path`. El servicio arranca con `debug=False` en `app/servicio.py`, por lo que el depurador interactivo no está activo en el modo de ejecución previsto. Esta conclusión no se extiende a otros modos de despliegue. Se mantiene la decisión de actualizar la dependencia.

El documento JSON se ha preparado y validado durante la práctica. La validación sintáctica no demuestra por sí sola la validez semántica del VEX.

Queda pendiente evaluar individualmente los demás avisos de Grype.

---

## Parte L — Trivy: dependencias y secretos

Se ha ejecutado Trivy 0.74.0 en modo filesystem, activando los escáneres de vulnerabilidades y secretos y excluyendo los directorios `venv` y `tools`.

### Comparación de herramientas SCA

| Severidad | Dependabot | Grype | Trivy |
|---|---|---|---|
| Critical | 0 | 0 | 0 |
| High | 0 | 1 | 1 |
| Medium | 0 | 11 | 11 |
| Low | 0 | 1 | 1 |
| Total | 0 | 13 | 13 |

Grype y Trivy coinciden en el número de vulnerabilidades detectadas y en su distribución por severidad. Todas disponen de una versión corregida.

Dependabot no reportó alertas en la revisión inicial (datos de la tabla); posteriormente mostró 13 con la misma distribución por severidad. La causa del retraso sigue sin determinarse.

### Detección de secretos

Trivy no ha reportado ningún secreto en esta ejecución, a pesar de las credenciales inseguras identificadas durante la auditoría manual. El símbolo `-` del resumen indica que la categoría de secretos no se analizó para `requirements.txt`; no equivale a un resultado de cero para ese archivo.

La ausencia de hallazgos no garantiza la ausencia de vulnerabilidades. Es necesario combinar distintas herramientas de análisis con la revisión manual.

**Evidencia:** [trivy-antes.txt](evidencias/trivy-antes.txt).

---

## Parte M — Correcciones de la auditoría

**PR #19 (Issue #5):** fusionado tras revisión de Samubrr. Se aplicaron consultas SQL parametrizadas, validación de nombres y ejecución sin shell, carga YAML segura, PBKDF2-HMAC-SHA256 con sal aleatoria y variables de entorno para las credenciales; se eliminó la exposición parcial de la clave en logs. La rotación de credenciales reales queda pendiente de confirmar.

El Quality Gate inicial falló por cobertura del código nuevo del 0 % (mínimo 80 %). Se añadieron pruebas unitarias, generación de coverage.xml en CI e importación en SonarQube Cloud (commit `9792f63`). La cobertura local del módulo corregido fue del 100 % (41 sentencias y 2 ramas); pre-commit pasó. El Quality Gate de main aparece en verde.

Code scanning pasó de 10 alertas abiertas a 1 abierta y 9 cerradas. No quedan alertas abiertas de CodeQL; queda una alerta High de SonarCloud (`python:S4502`, CSRF, `app/servicio.py:25`) pendiente de corrección. La interfaz de Security Hotspots indica 0 pendientes y advierte que estos hallazgos ahora aparecen en Issues. No se ha confirmado individualmente el motivo de cierre de las nueve alertas.

**PR #20 (Issue #6):** fusionado. Flask pasó de 3.0.0 a 3.1.3, Jinja2 de 3.1.2 a 3.1.6 y Werkzeug de 3.0.1 a 3.1.9. Se verificaron las versiones instaladas y `pip check` devolvió `No broken requirements found`. Issue #6 cerrado. Dependabot muestra 0 alertas abiertas y 13 cerradas.

Los cambios SAST corrigen el código propio; las actualizaciones SCA corrigen las versiones de las dependencias. Son controles complementarios.

---

## Parte N — Antes y después

| Medida | Antes | Después |
|---|---|---|
| Hallazgos de Semgrep en `app/` | 3 hallazgos en la prueba de bloqueo (captura, p. 18; alcance de un archivo) | Passed (sin hallazgos bloqueantes) |
| Alertas abiertas de CodeQL (Security → Code scanning) | Pendiente de recuperar recuento específico | 0 |
| Alertas abiertas totales de Code scanning | 10 | 1 |
| Vulnerabilidades en SonarQube Cloud (rama main) | Pendiente de recuperar recuento | 1 alerta de seguridad (CSRF) |
| Security Hotspots por revisar en SonarQube Cloud | Pendiente de recuperar recuento | 0 (clasificación obsoleta en la interfaz) |
| Vulnerabilidades de Grype sobre el SBOM | 13 | 0 |
| Alertas abiertas de Dependabot | 13 | 0 |
| Vulnerabilidades detectadas por Trivy | 13 | 0 |
| Secretos reportados por Trivy | 0 | 0 |

Evidencias posteriores: [SBOM](evidencias/sbom-despues.cyclonedx.json), [Grype](evidencias/grype-despues.txt) (resultado: `No vulnerabilities found`) y [Trivy](evidencias/trivy-despues.txt).

---

## Preguntas de comprobación (Sección 7 de la guía)

1. En Windows uso el navegador y la interfaz de VS Code. En Ubuntu (WSL2) están los archivos del proyecto, Python 3.12.3, el entorno virtual, Git y las herramientas de análisis. GitHub guarda el repositorio remoto, las revisiones, los workflows y las releases. Trabajo en Ubuntu porque se parece al entorno Linux de CI y evita diferencias de rutas, permisos y ejecución entre sistemas.
2. Una dependencia directa es la que decido incorporar, como Flask, declarado en `requirements.in`. Werkzeug llega porque Flask lo necesita: en `requirements.txt` aparece `# via flask`. El SBOM inicial incluye Flask 3.0.0 y Werkzeug 3.0.1. Aunque no elija directamente Werkzeug, también debo controlar sus vulnerabilidades.
3. Un source es el punto por el que entra un dato y un sink es una operación sensible que lo utiliza. En `servicio.py`, el parámetro `cliente` de la petición llega a `buscar_reportes_cliente` en `reporte_auditoria.py`, donde `cursor.execute` ejecuta la consulta. La corrección separa los parámetros de las instrucciones SQL.
4. El apóstrofo de `o'brien_ltd` provocaba un error de sintaxis y una respuesta HTTP 500 porque la consulta original mezclaba datos con instrucciones SQL. Es una evidencia de que la entrada podía afectar a la estructura de la consulta, aunque el error por sí solo no demuestra acceso indebido a datos. La parametrización corrige esa causa.
5. Semgrep mediante pre-commit permite detectar problemas antes de registrar un commit, sin esperar al servidor. En mi prueba inicial encontró tres hallazgos y después de corregir el código pasó. El hook local no basta porque depende del entorno de cada colaborador; SonarQube Cloud y CodeQL aportan análisis complementarios y controles centrales en GitHub.
6. No necesariamente. Las herramientas tienen reglas, técnicas y alcances diferentes. En mi matriz la revisión manual identificó credenciales y MD5, mientras que Trivy no reportó los secretos. Trivy y Grype sí detectaron 13 vulnerabilidades de dependencias. Semgrep encontró tres hallazgos en la prueba inicial. No he recuperado el detalle de todas las reglas SAST, por lo que no atribuyo detecciones concretas sin evidencia.
7. El PR #19 corrigió el código propio, mientras que el #20 actualizó las versiones de Flask, Jinja2 y Werkzeug. Dependabot compara las dependencias con avisos conocidos; CodeQL analiza el código. Corregir una consulta SQL no actualiza una biblioteca, y actualizar una biblioteca no corrige automáticamente una consulta escrita de forma insegura.
8. Borrar una credencial del archivo actual no invalida el valor que ya se publicó ni las copias del historial. Si era real, hay que revocarla o rotarla en el proveedor, revisar posibles usos indebidos y guardar la nueva fuera del código. Eliminarla del historial puede reducir exposición, pero no sustituye la revocación.
9. VEX permite comunicar de forma estructurada si una vulnerabilidad afecta al producto y por qué, en vez de ocultar una alerta sin explicación. En mi VEX marqué CVE-2024-34069 de Werkzeug 3.0.1 como `not_affected` con `vulnerable_code_not_in_execute_path`, porque el depurador está desactivado en el modo previsto. La conclusión depende de esa configuración; además actualicé Werkzeug.
10. El instalador fija versiones y compara el SHA-256 del archivo descargado con el publicado antes de utilizarlo. Una coincidencia indica que los bytes son los esperados, pero no prueba que el origen sea legítimo o que el binario sea inocuo. El caso Trivy de marzo de 2026 descrito en la guía demuestra que incluso la infraestructura de publicación de una herramienta de seguridad puede estar comprometida. Conviene verificar también procedencia y firmas de confianza.
11. Gitleaks no encontró secretos en el directorio actual, pero encontró dos credenciales en el commit inicial al usar la regla personalizada. Git conserva versiones anteriores. La baseline solo excluye hallazgos históricos concretos del resultado; la medida que invalida una credencial real es su revocación o rotación, que aún no he confirmado.
12. Exigir pip-audit desde el principio habría bloqueado cambios por las vulnerabilidades heredadas. Primero actualicé las dependencias en el PR #20 y después incorporé la puerta SCA en el #23. El ratchet o trinquete consiste en elevar el nivel de exigencia una vez saneado el proyecto para impedir regresiones, como se comprobó en el PR #32.
13. Dependabot informa de versiones vulnerables y puede proponer actualizaciones. pip-audit audita las dependencias durante CI y, al ser un check obligatorio, impide fusionar normalmente un PR si falla. En el PR #32 detectó PYSEC-2026-2320 en Werkzeug 3.1.5; los otros seis checks pasaron. El PR se cerró sin fusionar y se conservó Werkzeug 3.1.9 en main.
14. `gh attestation verify` verificó la huella del paquete y su procedencia firmada, vinculada al repositorio y workflow de la etiqueta v1.0.0. También verifiqué la atestación CycloneDX. La copia alterada no tenía una atestación correspondiente. SHA256SUMS permite comprobar integridad respecto a las huellas publicadas, pero no autentica por sí mismo al productor, ya que alguien podría sustituir ambos archivos. Ninguna de estas comprobaciones garantiza que el código carezca de vulnerabilidades.
15. Un Issue público podría revelar información antes de que exista una corrección. El canal privado permite coordinar el análisis y la solución con el investigador. SECURITY.md indica cómo comunicar hallazgos, las versiones soportadas y las expectativas de respuesta. En el simulacro el aviso quedó en Draft, con crédito al informante y sin solicitar CVE.
16. Maintained obtuvo 0 porque el repositorio tenía menos de 90 días, según Scorecard. No es por sí mismo una vulnerabilidad ni demuestra abandono. El 6.9/10 global y el detalle de cada check ayudan a identificar mejoras, pero debo interpretar las razones y el contexto, no tratar la puntuación como una certificación.
17. Ahora dispongo de evidencias verificables de revisiones, análisis de seguridad, inventarios SBOM, VEX, política de seguridad y publicación con atestaciones. Todavía no hay una evaluación formal completa de riesgos, documentación técnica completa del Anexo VII, declaración UE de conformidad ni marcado CE. No dispongo aquí de mi respuesta B5 original, por lo que queda pendiente precisar qué evidencias había imaginado entonces y compararlas literalmente con las actuales.

## Backlog del laboratorio (Issues)

| Issue | Título | PR o evidencia de cierre |
|---|---|---|
| #1 | Adopt an international pull request template | PR #14 |
| #2 | Run SAST (SonarQube Cloud and CodeQL) on every pull request | PR #15 |
| #3 | Block insecure commits with a Semgrep pre-commit hook | PR #16 |
| #4 | Enable Dependabot alerts and security updates | PR #17 - I.3 completado|
| #5 | Remediate the findings of the security audit | PR #19 |
| #6 | Upgrade the vulnerable dependencies | PR #20 |
| #7 | Publish the audit log and the before/after evidence | PR #21 |
| #8 | Detect ReportAudit credentials in the whole Git history | PR #22; Issue cerrado |
| #9 | Make SCA and secret scanning required checks on main |  PR #23, #26, #31, prueba #32 cerrada sin fusionar y PR #33 |
| #10 | Publish a security policy and a private vulnerability reporting channel | PR #27; Issue cerrado tras simulacro |
| #11 | Release v1.0.0 with an SBOM and signed provenance | PR #28; Release v1.0.0 verificada; Issue cerrado |
| #12 | Measure supply-chain maturity with OpenSSF Scorecard | PR #29; Scorecard 6.9/10 |
| #13 | Build the CRA evidence index | PR #30 y actualización #33; Issue cerrado |



---

## Bloque final — Publicar y demostrar (Partes O–T)

### O. Secretos en el historial (Gitleaks)

| Escaneo | Comando | N.º de hallazgos | Commits |
|---|---|---|---|
| Código actual | `gitleaks dir app` | 0 | N/A |
| Historial | `gitleaks git .` | 1 | `117c36f` |
| Historial con regla propia | `gitleaks git . -c .gitleaks.toml` | 2 | `117c36f` |
| Historial tras .gitleaksignore | `gitleaks git . -c .gitleaks.toml` | 0 | N/A |

Se ha instalado Gitleaks 8.30.1 verificando su integridad mediante SHA-256

La regla personalizada permite detectar tanto NOTIFICATION_API_KEY como SMTP_PASSWORD en el commit inicial

El código actual no contiene secretos detectados por Gitleaks, pero las credenciales antiguas permanecen en el historial de Git

La baseline registra los dos hallazgos históricos. Esto no elimina las credenciales del historial ni sustituye su revocación si son reales

Evidencia: [gitleaks-historial.json](evidencias/gitleaks-historial.json)

### P. Puertas obligatorias en main

| Check | ¿Exigido en main? | Resultado del PR de prueba #32 |
|---|---|---|
| SAST - SonarQube Cloud | Sí | Passed |
| SAST - CodeQL | Sí | Passed |
| SCA - pip-audit | Sí | Failed por detección de vulnerabilidades |
| Secretos - Gitleaks | Sí | Passed |

Mediante el PR #23 se incorporaron pip-audit y Gitleaks al pipeline de GitHub Actions, 
manteniendo los análisis existentes de SonarQube Cloud y CodeQL

Se activaron Secret Scanning y Push Protection en GitHub

Durante la primera prueba SCA se produjo una incompatibilidad entre Flask 3.1.3 y Werkzeug 3.0.1

Se repitió la prueba con Werkzeug 3.1.5, obteniendo un fallo de pip-audit y resultados satisfactorios en SonarQube Cloud, CodeQL y Gitleaks

El segundo commit de prueba (734d4fb) se subió accidentalmente a main. Mediante el PR #26, 
revisado por Samubrr y fusionado correctamente, se restauró Werkzeug 3.1.9

Esta incidencia demuestra la importancia de aplicar las reglas de protección de main también a los administradores del repositorio

Posteriormente, se eliminó el parámetro no reconocido disable-pip del workflow de seguridad

La prueba definitiva se realizó mediante el PR #32, en estado Draft, utilizando Werkzeug 3.1.5

pip-audit detectó la vulnerabilidad PYSEC-2026-2320, confirmando el funcionamiento de la puerta SCA.
Los otros seis checks finalizaron correctamente

Se verificó que los cuatro controles de seguridad son obligatorios para fusionar cambios en main

El PR de prueba #32 se cerró sin fusionar, preservando la versión corregida de Werkzeug 3.1.9 en main

Evidencia:
https://github.com/juanmi2109/reportaudit-lab/pull/32

Conclusión: los controles SAST, SCA y de detección de secretos actúan como barreras complementarias para evitar la introducción de vulnerabilidades

### Q. Divulgación coordinada (simulacro)

- Informe recibido de: Samubrr
- Identificador: GHSA-8v9q-xwc9-w65x
- Severidad: High (7.5/10)
- Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N
- CWE: CWE-89 (SQL Injection)
- Ecosistema: pip
- Paquete: reportaudit
- Versiones afectadas: anteriores a 1.0.0
- Versión corregida: 1.0.0
- Estado del aviso: Draft

Se ha publicado SECURITY.md y activado el canal privado de vulnerabilidades. 
Se ha gestionado el informe de Samubrr y reconocido su colaboración.

El aviso permanece privado y no se ha solicitado un CVE, por tratarse de un simulacro académico.

### R. Versión 1.0.0 verificable

| Comprobación | Comando | Resultado |
|---|---|---|
| Huellas SHA-256 | `sha256sum -c SHA256SUMS` | OK en ambos archivos |
| Procedencia SLSA | `gh attestation verify` | Verification succeeded |
| SBOM atestado | `gh attestation verify --predicate-type https://cyclonedx.org/bom` | Verification succeeded |
| Archivo alterado | `gh attestation verify alterado.tar.gz` | Rechazado (HTTP 404) |

Se ha publicado ReportAudit v1.0.0 con SBOM CycloneDX, huellas SHA-256 y atestaciones firmadas mediante Sigstore

La verificación confirma la integridad y procedencia del paquete, pero no garantiza la ausencia de vulnerabilidades

Release:
https://github.com/juanmi2109/reportaudit-lab/releases/tag/v1.0.0

### S. Madurez (OpenSSF Scorecard)

| Check | Puntuación (0–10) | Qué la explica |
|---|---|---|
| Puntuación global | 6.9 | Evaluación de las prácticas de seguridad del repositorio |
| Maintained | 0 | Repositorio creado hace menos de 90 días |
| Pinned-Dependencies | 0 | Acciones referenciadas mediante etiquetas y no mediante hashes |
| CII-Best-Practices | 0 | No dispone del distintivo de buenas prácticas de OpenSSF |
| Fuzzing | 0 | No se han incorporado pruebas de fuzzing |
| License | 0 | No se ha detectado un archivo de licencia |
| Contributors | 0 | No se han detectado organizaciones o empresas contribuyentes |

Otros resultados destacados:

- Security-Policy: 10/10.
- Token-Permissions: 10/10.
- Vulnerabilities: 10/10.
- Dangerous-Workflow: 10/10.
- Dependency-Update-Tool: 10/10.
- SAST: 9/10.
- CI-Tests: 9/10.
- Code-Review: 8/10.
- Signed-Releases: 8/10.

Scorecard mide la adopción de buenas prácticas, pero no certifica que el software sea seguro
Una puntuación baja debe interpretarse en función del contexto y la madurez del proyecto

PR #29 fusionado y workflow ejecutado correctamente

Resultados:
https://scorecard.dev/viewer/?uri=github.com/juanmi2109/reportaudit-lab

### T. Expediente de evidencias

Índice preparado en [docs/cra/expediente-evidencias.md](cra/expediente-evidencias.md). PR #30 y actualización #33 fusionados. Los 13 Issues están cerrados; el cierre del milestone ha sido confirmado por el alumno. La comparación exacta con B5 requiere consultar la respuesta original de la Práctica 2