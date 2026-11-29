# Cómo preparar los datos para la revisión

Esta guía es para quien ya pidió la revisión por escrito y recibió la confirmación por correo. Explica qué datos exportar de tu cuenta de AWS y cómo enviarlos.

> **Nadie entra a tu cuenta.** Tú exportas los datos y los envías. No compartas claves de acceso, contraseñas ni accesos a la consola: si llegan, se descartan sin abrirlas.

Tiempo estimado: entre 30 y 45 minutos. Costo en AWS: 0 USD si sigues los pasos tal como están (ver [Costos](#costos)).

## Índice

- [Qué vas a enviar](#qué-vas-a-enviar)
- [Paso 1: Corre los cinco scripts](#paso-1-corre-los-cinco-scripts)
- [Paso 2: Exporta los costos de Cost Explorer](#paso-2-exporta-los-costos-de-cost-explorer)
- [Paso 3: Exporta la cobertura de Savings Plans y reservas](#paso-3-exporta-la-cobertura-de-savings-plans-y-reservas)
- [Paso 4: Exporta las recomendaciones de Compute Optimizer](#paso-4-exporta-las-recomendaciones-de-compute-optimizer)
- [Paso 5: Revisa y envía los archivos](#paso-5-revisa-y-envía-los-archivos)
- [Paso 6: Limpia al terminar](#paso-6-limpia-al-terminar)
- [Costos](#costos)
- [Qué datos incluyen los archivos](#qué-datos-incluyen-los-archivos)

## Qué vas a enviar

Crea una carpeta llamada `revision-aws` y guarda ahí todo lo que exportes:

| Archivo | De dónde sale | Paso |
|---|---|---|
| `01_gp2_a_gp3.json` … `05_nat_sin_endpoints.json` | Los cinco scripts de este repositorio | 1 |
| `costo-por-servicio.csv` | Cost Explorer | 2 |
| `costo-por-tipo-de-uso.csv` | Cost Explorer | 2 |
| `cobertura-savings-plans.csv` | Cost Explorer | 3 |
| `cobertura-reservas.csv` | Cost Explorer (solo si tienes instancias reservadas) | 3 |
| `co-ec2-<región>.json`, `co-ebs-<región>.json`, `co-lambda-<región>.json` | Compute Optimizer | 4 |

Si tu empresa tiene varias cuentas en una organización, haz los pasos 2 y 3 desde la **cuenta de administración** (la que paga): así los costos incluyen todas las cuentas. Los pasos 1 y 4 se hacen en cada cuenta que quieras incluir en la revisión.

## Paso 1: Corre los cinco scripts

Si todavía no lo hiciste, sigue la [guía paso a paso](guia-de-uso.md) hasta el paso 7: instala los scripts y crea el perfil de solo lectura `desperdicios`.

Después, desde la carpeta de los scripts, guarda los cinco resultados en formato JSON. En Mac o Linux:

```bash
mkdir -p ~/revision-aws
for script in scripts/0*.py; do
  python "$script" --profile desperdicios --json > ~/revision-aws/"$(basename "$script" .py)".json
done
```

Al terminar deberías tener cinco archivos `.json` en `~/revision-aws`. Si un script muestra un error de permisos, revisa [Si algo sale mal](guia-de-uso.md#si-algo-sale-mal) en la guía y envía igual el resto.

## Paso 2: Exporta los costos de Cost Explorer

Usa la consola, no la línea de comandos: la consola de Cost Explorer es gratuita y la API cobra cada consulta.

1. Entra a https://console.aws.amazon.com/costmanagement/ y en el menú de la izquierda haz clic en **Cost Explorer**.
2. En el panel de la derecha, en **Rango de fechas** (*Date range*), elige los **últimos 6 meses**.
3. En **Granularidad** (*Granularity*) elige **Mensual** (*Monthly*).
4. En **Dimensión** o **Agrupar por** (*Group by*) elige **Servicio** (*Service*).
5. Debajo del gráfico, haz clic en **Descargar como CSV** (*Download as CSV*). Guarda el archivo como `costo-por-servicio.csv`.
6. Cambia **Agrupar por** a **Tipo de uso** (*Usage type*) y descarga otra vez. Guarda el archivo como `costo-por-tipo-de-uso.csv`.

El segundo archivo permite ver transferencia de datos, horas de NAT Gateway y otros cargos que el agrupado por servicio esconde.

## Paso 3: Exporta la cobertura de Savings Plans y reservas

1. En el mismo menú de la izquierda, abre **Savings Plans → Informe de cobertura** (*Coverage report*).
2. Elige los **últimos 3 meses** y granularidad **Mensual**.
3. Haz clic en **Descargar CSV** (*Download CSV*). Guarda el archivo como `cobertura-savings-plans.csv`.
4. Si tu empresa compró instancias reservadas (EC2, RDS, ElastiCache u otras), abre **Reservas → Informe de cobertura** (*Reservations → Coverage report*), usa el mismo rango y descarga `cobertura-reservas.csv`.

Si nunca compraron Savings Plans ni reservas, el informe sale en cero. Envíalo igual: que la cobertura sea cero también es un dato para la revisión.

## Paso 4: Exporta las recomendaciones de Compute Optimizer

Compute Optimizer es un servicio gratuito de AWS que analiza el uso de tus servidores, discos y funciones Lambda y sugiere tamaños más baratos.

### 4.1 Comprueba que está activado

1. En la consola busca **Compute Optimizer**.
2. Si ves un botón **Comenzar** (*Get started*), el servicio no está activado. Actívalo con **Habilitar** (*Opt in*). Es gratis, pero AWS puede tardar hasta un día en generar las primeras recomendaciones. Avisa por correo y sigue con el paso 5: este paso lo envías cuando estén listas.
3. Si ves un tablero con hallazgos, ya está activado.

Activar Compute Optimizer es el único paso de esta guía que cambia algo en tu cuenta, y solo enciende el análisis. Si prefieres no hacerlo, sáltate el paso 4: la revisión se hace igual, con menos detalle en el ajuste de tamaño.

### 4.2 Da permiso de lectura al perfil

El perfil `desperdicios` no puede leer Compute Optimizer. Agrégale la política administrada por AWS que solo da lectura:

1. En la consola ve a **IAM → Usuarios → aws-desperdicios**.
2. Haz clic en **Agregar permisos → Agregar permisos** (*Add permissions*).
3. Elige **Adjuntar políticas directamente** (*Attach policies directly*).
4. Busca `ComputeOptimizerReadOnlyAccess`, marca la casilla y haz clic en **Siguiente** y luego en **Agregar permisos**.

### 4.3 Exporta las recomendaciones

Compute Optimizer trabaja por región. Cambia `us-east-1 sa-east-1` por las regiones donde tienes recursos:

```bash
for region in us-east-1 sa-east-1; do
  aws compute-optimizer get-ec2-instance-recommendations --profile desperdicios --region "$region" --output json > ~/revision-aws/co-ec2-"$region".json
  aws compute-optimizer get-ebs-volume-recommendations --profile desperdicios --region "$region" --output json > ~/revision-aws/co-ebs-"$region".json
  aws compute-optimizer get-lambda-function-recommendations --profile desperdicios --region "$region" --output json > ~/revision-aws/co-lambda-"$region".json
done
```

Si un archivo queda casi vacío (por ejemplo, `{"instanceRecommendations": []}`), es porque no hay recursos de ese tipo en esa región o todavía no hay recomendaciones. Envíalo igual.

## Paso 5: Revisa y envía los archivos

1. Abre algunos archivos y revisa que no haya nada que tu empresa no quiera compartir (ver [Qué datos incluyen los archivos](#qué-datos-incluyen-los-archivos)).
2. Comprime la carpeta `revision-aws` en un solo archivo `.zip`.
3. **Responde al correo de confirmación** con el `.zip` adjunto. Si pesa más de 20 MB, compártelo con un enlace de Google Drive, OneDrive o Dropbox con acceso solo para el correo que te escribió.

El plazo de 5 días hábiles empieza cuando llegan el pago y los archivos.

## Paso 6: Limpia al terminar

Cuando envíes los archivos:

1. Quita la política `ComputeOptimizerReadOnlyAccess` del usuario `aws-desperdicios`: **IAM → Usuarios → aws-desperdicios → Permisos**, marca la política y haz clic en **Eliminar** (*Remove*).
2. Si no vas a volver a usar los scripts, sigue el [paso 12 de la guía](guia-de-uso.md#paso-12-limpia-al-terminar) para borrar la clave de acceso y el usuario.

Compute Optimizer puede quedar activado: no cobra. Si prefieres desactivarlo, ve a **Compute Optimizer → Configuración de la cuenta** (*Account settings*).

## Costos

| Paso | Costo |
|---|---|
| 1. Scripts | 0 USD. Solo hacen llamadas `Describe*`, `Get*` y `List*`, que no se cobran. |
| 2 y 3. Cost Explorer desde la consola | 0 USD. La API de Cost Explorer cobra USD 0,01 por consulta; por eso esta guía usa la consola. |
| 4. Compute Optimizer | 0 USD. Las recomendaciones básicas son gratuitas. |

## Qué datos incluyen los archivos

**Incluyen:** el número de cuenta de AWS, los IDs y nombres de recursos (volúmenes, instancias, grupos de logs, NAT Gateways, funciones Lambda), sus etiquetas, regiones, tamaños, métricas de uso y los costos mensuales por servicio y tipo de uso.

**No incluyen:** contraseñas, claves de acceso, contenido de discos o bases de datos, ni el contenido de los logs.

Si las etiquetas o los nombres de recursos tienen información sensible (nombres de clientes, por ejemplo), puedes reemplazarla en los archivos antes de enviarlos. Mantén el mismo reemplazo en todos los archivos, así los datos siguen siendo consistentes.

Los archivos se usan solo para esta revisión y se borran cuando se entrega el informe y se cierra la ronda de preguntas.
