## Descripción general

Este repositorio contiene un proyecto académico y completamente simulado de inteligencia artificial para estimar niveles de riesgo de incumplimiento en solicitudes de crédito hipotecario.

La solución fue diseñada como un caso de uso para un área de riesgos individuales y considera variables asociadas con el comportamiento financiero y crediticio de los clientes, como scores, utilización del crédito, historial de pagos, cuentas abiertas y cerradas, antigüedad crediticia, créditos internos y externos, monto solicitado y relación deuda-ingreso.

El proyecto no se limita al entrenamiento de un modelo de machine learning. También incorpora prácticas de:

- MLOps.
- GitOps.
- Validación automática de datos.
- Comparación y selección de modelos.
- Versionado de artefactos.
- Explicabilidad global y local.
- Auditoría de equidad.
- Monitoreo de drift.
- Gobierno del modelo.
- Preparación para integración y despliegue continuo.

> **Aviso importante:** este proyecto utiliza datos 100% sintéticos. No contiene datos reales de clientes, reglas internas, políticas crediticias ni información confidencial de BBVA. Tampoco representa una solución oficial de BBVA.

---

## Objetivo del proyecto

Construir un prototipo de inteligencia artificial capaz de estimar una probabilidad simulada de incumplimiento a 12 meses y clasificar cada solicitud hipotecaria en uno de los siguientes niveles:

- `LOW`: riesgo bajo.
- `MEDIUM`: riesgo medio.
- `HIGH`: riesgo alto.

El resultado del modelo está diseñado únicamente como una señal de priorización para revisión humana.

El sistema:

- No aprueba créditos.
- No rechaza créditos.
- No modifica condiciones financieras.
- No determina tasas de interés.
- No sustituye el juicio de un analista.
- No genera una decisión crediticia automatizada.

---

## Alcance

El notebook ejecuta de forma automática el siguiente flujo:

1. Generación de datos hipotecarios sintéticos.
2. Validación de estructura, rangos, duplicados y valores faltantes.
3. División temporal en entrenamiento, validación y prueba.
4. Preprocesamiento de variables numéricas y categóricas.
5. Entrenamiento de múltiples modelos candidatos.
6. Comparación mediante métricas de discriminación, clasificación y calibración.
7. Selección del modelo champion.
8. Evaluación sobre la muestra de prueba.
9. Generación de explicabilidad global y local.
10. Auditoría de equidad por grupos de edad.
11. Creación de un perfil de referencia para monitoreo.
12. Simulación de un lote productivo con drift.
13. Evaluación de Population Stability Index.
14. Versionado del modelo mediante fecha y huella SHA-256.
15. Registro de experimentos y bitácoras de auditoría.
16. Generación automática de artefactos para MLOps y GitOps.
17. Creación de evidencias visuales y reportes técnicos.

---

## Variables consideradas

### Variables predictivas

El modelo utiliza variables sintéticas como:

| Variable | Descripción |
|---|---|
| `behavioral_segment` | Segmento comportamental del cliente |
| `behavioral_score` | Score de comportamiento crediticio |
| `reactive_score` | Score reactivo |
| `bc_score` | Score de buró de crédito |
| `requested_amount` | Monto hipotecario solicitado |
| `monthly_income` | Ingreso mensual |
| `employment_seniority_months` | Antigüedad laboral |
| `open_accounts` | Número de cuentas abiertas |
| `closed_accounts` | Número de cuentas cerradas |
| `highest_credit_line` | Línea de crédito histórica más alta |
| `payment_history_pct` | Porcentaje histórico de pagos cumplidos |
| `oldest_account_months` | Antigüedad de la cuenta más antigua |
| `previous_bbva_loans` | Créditos internos simulados anteriores |
| `external_loans` | Créditos externos simulados |
| `overdue_accounts` | Número de cuentas vencidas |
| `inquiries_6m` | Consultas de crédito en seis meses |
| `credit_utilization` | Porcentaje de utilización del crédito |
| `debt_to_income` | Relación deuda-ingreso |
| `mortgage_ltv` | Relación préstamo-valor del inmueble |

### Variable objetivo

```text
default_12m
