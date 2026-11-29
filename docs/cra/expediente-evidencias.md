# Expediente de evidencias — ReportAudit 1.0.0

- Repositorio: https://github.com/juanmi2109/reportaudit-lab
- Versión: v1.0.0
- Fecha: 2026-11-29
- Responsable: Juan Miguel Hernández Romero

Índice académico de evidencias frente al Reglamento (UE) 2024/2847 (CRA). No constituye una declaración de conformidad. Los enlaces son rutas del repositorio y deben comprobarse antes de la entrega.

| # | Requisito | Referencia | Evidencia y alcance | Enlace | Cómo lo verifica un tercero |
|---|---|---|---|---|---|
| 1 | Ausencia de vulnerabilidades explotables conocidas | Anexo I, Parte I, 2.a | Grype y Trivy: 13 a 0; VEX; queda una alerta CSRF y no se afirma ausencia total de riesgo | [Informes](https://github.com/juanmi2109/reportaudit-lab/tree/v1.0.0/docs/evidencias) | Abrir grype-despues.txt, trivy-despues.txt y reportaudit.openvex.json; consultar también Code scanning y checks del commit etiquetado |
| 2 | Configuración segura por defecto | Anexo I, Parte I, 2.b | Correcciones YAML, credenciales fuera del código, depuración desactivada; alerta CSRF pendiente | [PR #19](https://github.com/juanmi2109/reportaudit-lab/pull/19/files) | Revisar cambios y código de servicio; consultar hallazgos de SonarCloud |
| 3 | Protección frente a accesos no autorizados | Anexo I, Parte I, 2.d | Variables de entorno, regla de Gitleaks y push protection; revocación de secretos reales no confirmada | [Regla](https://github.com/juanmi2109/reportaudit-lab/blob/main/.gitleaks.toml), [informe](https://github.com/juanmi2109/reportaudit-lab/blob/main/docs/evidencias/gitleaks-historial.json) | Revisar regla y reporte censurado; ejecutar tools/gitleaks dir app -c .gitleaks.toml --redact tras instalar la herramienta |
| 4 | Inventario de componentes | Anexo I, Parte II, 1 | SBOM CycloneDX de v1.0.0 atestado | [Release](https://github.com/juanmi2109/reportaudit-lab/releases/tag/v1.0.0) | Descargar los artefactos y ejecutar `gh attestation verify reportaudit-1.0.0.tar.gz --repo juanmi2109/reportaudit-lab --predicate-type https://cyclonedx.org/bom` |
| 5 | Corrección de vulnerabilidades | Anexo I, Parte II, 2 | Dependabot y PR #20; restauración #26; control SCA obligatorio y validado mediante el PR de prueba #32 | [PR #20](https://github.com/juanmi2109/reportaudit-lab/pull/20), [PR #26](https://github.com/juanmi2109/reportaudit-lab/pull/26), [PR #32](https://github.com/juanmi2109/reportaudit-lab/pull/32) | Revisar las versiones corregidas y comprobar que pip-audit detectó vulnerabilidades en el PR #32, cerrado sin fusionar |
| 6 | Revisiones y pruebas periódicas | Anexo I, Parte II, 3 | CI por PR y Scorecard semanal; resultado 6.9/10 el 29-11-2026 | [Actions](https://github.com/juanmi2109/reportaudit-lab/actions), [Scorecard](https://scorecard.dev/viewer/?uri=github.com/juanmi2109/reportaudit-lab) | Abrir ejecuciones y consultar la fecha y puntuaciones del informe |
| 7 | Información sobre vulnerabilidades corregidas | Anexo I, Parte II, 4 | Simulacro privado de aviso, GHSA-8v9q-xwc9-w65x, CVSS 7.5, CWE-89; no publicado | [Borrador privado](https://github.com/juanmi2109/reportaudit-lab/security/advisories/GHSA-8v9q-xwc9-w65x) | Solo colaboradores autorizados: comprobar Draft, versiones y crédito; no solicitar CVE ni publicar |
| 8 | Divulgación coordinada | Anexo I, Parte II, 5 | Política y canal privado habilitado | [Política](https://github.com/juanmi2109/reportaudit-lab/security/policy) | Leer condiciones y plazos de respuesta; verificar canal privado con acceso autorizado |
| 9 | Contacto para avisos | Anexo I, Parte II, 6 | Enlace al formulario privado en SECURITY.md | [Formulario](https://github.com/juanmi2109/reportaudit-lab/security/advisories/new) | Comprobar el enlace con una cuenta autorizada, sin enviar un aviso de prueba innecesario |
| 10 | Distribución segura | Anexo I, Parte II, 7 | SHA-256 y procedencia Sigstore verificadas; copia alterada rechazada | [Release](https://github.com/juanmi2109/reportaudit-lab/releases/tag/v1.0.0) | Descargar archivos; ejecutar `sha256sum -c SHA256SUMS` y `gh attestation verify reportaudit-1.0.0.tar.gz --repo juanmi2109/reportaudit-lab` |
| 11 | Período de soporte | Art. 13.8 | Política declara soporte de 1.x hasta 2031-11-30 | [SECURITY.md](https://github.com/juanmi2109/reportaudit-lab/blob/main/SECURITY.md) | Leer Supported versions y comprobar fecha; declaración académica, no prueba de mantenimiento futuro |
| 12 | Trazabilidad de cambios | Buena práctica, no requisito literal | Issues, PR revisados, cuatro checks obligatorios en main y prueba SCA validada; se documentó y revirtió un push accidental | [PR cerrados](https://github.com/juanmi2109/reportaudit-lab/pulls?q=is%3Apr+is%3Aclosed), [Milestones](https://github.com/juanmi2109/reportaudit-lab/milestones), [PR #26](https://github.com/juanmi2109/reportaudit-lab/pull/26), [PR #32](https://github.com/juanmi2109/reportaudit-lab/pull/32) | Revisar aprobaciones, checks, cierre del PR de prueba sin fusionar y estado del milestone |

## Límites del expediente

No incluye una evaluación formal completa de riesgos, documentación técnica del Anexo VII, declaración UE de conformidad ni marcado CE

La prueba SCA aislada se ha completado satisfactoriamente mediante el PR #32 y los cuatro controles de seguridad son obligatorios en main

Quedan pendientes la alerta CSRF, la confirmación de revocación de credenciales reales y la verificación de la prohibición de bypass para administradores

No se afirma que la versión esté libre de vulnerabilidades ni que cumpla íntegramente la CRA