---
name: indice
description: "Índice de los 64 formularios de Contratos civiles y consumo — Contestaciones y oposiciones, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Contratos civiles y consumo — Contestaciones y oposiciones, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras: índice de formularios

> Plugin `formularios-contratos-consumo-y-danos-escritos-y-documentos` · 64 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los contratos entre particulares y con consumidores: compraventa, préstamo, permuta, obra y servicios, renta vitalicia, arras y opción de compra, reclamaciones de consumo y cláusulas abusivas, y resolución e incumplimiento de contratos. Los accidentes, seguros y daños están en `formularios-accidentes-y-responsabilidad-civil`.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-contratos-consumo-y-danos-escritos-y-documentos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-contratos-consumo-y-danos`: Demandas y solicitudes I
- `formularios-contratos-consumo-y-danos-demandas-2`: Demandas y solicitudes II
- `formularios-contratos-consumo-y-danos-demandas-3`: Demandas y solicitudes III
- `formularios-contratos-consumo-y-danos-contratos-1`: Contratos y pactos I
- `formularios-contratos-consumo-y-danos-contratos-2`: Contratos y pactos II
- `formularios-contratos-consumo-y-danos-contratos-3`: Contratos y pactos III

### Contestaciones, oposiciones y alegaciones (5)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0769 | Contestación a la demanda de rescisión por lesión (Derecho civil catalán) | `contestacion-demanda-rescision-lesion-derecho-civil-civ-0769` |
| CIV-0804 | Contestación del demandado a la demanda por incumplimiento de venta de bienes muebles a plazos | `contestacion-demandado-demanda-incumplimiento-venta-civ-0804` |
| CIV-0855 | Contestación a la demanda alegando nulidad de la compraventa de vivienda por dolo | `contestacion-demanda-alegando-nulidad-compraventa-civ-0855` |
| CIV-2555 | Contestación del administrador de la sociedad vendedora a la demanda de rebaja del precio | `contestacion-administrador-sociedad-vendedora-demanda-civ-2555` |
| CIV-2556 | Contestación a la demanda de rebaja de precio por falta de cabida, con reconvención sobre las arras | `contestacion-demanda-rebaja-precio-falta-cabida-civ-2556` |
### Estatutos, actas, certificaciones y escrituras (23)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0796 | Escritura de poder para realizar actos de disposición | `escritura-poder-realizar-actos-disposicion-civ-0796` |
| CIV-2578 | Escritura de venta de un bien ganancial con autorización judicial | `escritura-venta-bien-ganancial-autorizacion-judicial-civ-2578` |
| CIV-2584 | Escritura pública de compraventa de bienes muebles | `escritura-publica-compraventa-bienes-muebles-civ-2584` |
| CIV-2589 | Escritura en que el vendedor ejercita el retracto convencional o derecho de retro | `escritura-vendedor-ejercita-retracto-convencional-civ-2589` |
| CIV-2602 | Escritura de dación en pago de un bien para extinguir una deuda | `escritura-dacion-pago-bien-extinguir-deuda-civ-2602` |
| CIV-2603 | Poder general sin límites para administrar, disponer y realizar actos de comercio | `poder-general-sin-limites-administrar-disponer-civ-2603` |
| CIV-2605 | Escritura de compraventa de VPO por un matrimonio en gananciales con subrogación en la hipoteca | `escritura-compraventa-vpo-matrimonio-gananciales-civ-2605` |
| CIV-2606 | Escritura de compraventa otorgada en cumplimiento de una sentencia | `escritura-compraventa-otorgada-cumplimiento-sentencia-civ-2606` |
| CIV-2611 | Escritura por la que el deudor cede a su acreedor un crédito que está reclamando judicialmente | `escritura-deudor-cede-acreedor-credito-esta-reclamando-civ-2611` |
| CIV-2646 | Escritura pública de compraventa de local comercial con pacto de retroventa | `escritura-publica-compraventa-local-comercial-pacto-civ-2646` |
| CIV-2649 | Escritura pública por la que se concede una opción de compra sobre una finca | `escritura-publica-concede-opcion-compra-sobre-finca-civ-2649` |
| CIV-2651 | Escritura de compraventa que ejecuta una opción de compra anterior | `escritura-compraventa-ejecuta-opcion-compra-anterior-civ-2651` |
| CIV-2657 | Escritura de carta de pago del precio aplazado y cancelación de la condición resolutoria | `escritura-carta-pago-precio-aplazado-cancelacion-civ-2657` |
| CIV-2662 | Acta notarial en la que el lesionado declara estar indemnizado y renuncia a las acciones | `acta-notarial-lesionado-declara-estar-indemnizado-civ-2662` |
| CIV-2664 | Escritura pública de opción de compra unilateral a favor de una de las partes | `escritura-publica-opcion-compra-unilateral-favor-partes-civ-2664` |
| CIV-2674 | Escritura de permuta de dos bienes de igual valor | `escritura-permuta-dos-bienes-igual-valor-civ-2674` |
| CIV-2676 | Poder de los padres de un novillero menor para su representación y dirección artística | `poder-padres-novillero-menor-representacion-direccion-civ-2676` |
| CIV-2678 | Escritura que revoca un poder otorgado anteriormente | `escritura-revoca-poder-otorgado-anteriormente-civ-2678` |
| CIV-2679 | Poder para administrar y disponer de una vivienda | `poder-administrar-disponer-vivienda-civ-2679` |
| CIV-2680 | Escritura de compraventa con pago del precio en el momento de firmar | `escritura-compraventa-pago-precio-momento-firmar-civ-2680` |
| CIV-2684 | Escritura de permuta de bienes de valor desigual | `escritura-permuta-bienes-valor-desigual-civ-2684` |
| CIV-2685 | Escritura de compraventa en la que el vendedor declara haber cobrado ya el precio | `escritura-compraventa-vendedor-declara-haber-cobrado-civ-2685` |
| CIV-2686 | Escritura de compraventa de vivienda arrendada con pago aplazado, intereses y condición resolutoria | `escritura-compraventa-vivienda-arrendada-pago-aplazado-civ-2686` |
### Comunicaciones, requerimientos y cartas (23)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0691 | Reclamación extrajudicial previa de los gastos de formalización de una hipoteca | `reclamacion-extrajudicial-previa-gastos-formalizacion-civ-0691` |
| CIV-0700 | Requerimiento al promotor para resolver la compraventa de vivienda sobre plano y devolver lo pagado | `requerimiento-promotor-resolver-compraventa-vivienda-civ-0700` |
| CIV-0701 | Requerimiento al vendedor para resolver la compraventa de una plaza de garaje por incumplimiento | `requerimiento-vendedor-resolver-compraventa-plaza-civ-0701` |
| CIV-0702 | Requerimiento para resolver la compraventa de inmueble por retraso y devolver lo pagado | `requerimiento-resolver-compraventa-inmueble-retraso-civ-0702` |
| CIV-0707 | Comunicación al vendedor de falta de conformidad del producto de uso especial y reparación | `comunicacion-vendedor-falta-conformidad-producto-uso-civ-0707` |
| CIV-0708 | Comunicación al vendedor de la resolución del contrato por reparación o sustitución insatisfactoria | `comunicacion-vendedor-resolucion-contrato-reparacion-civ-0708` |
| CIV-0711 | Comunicación al vendedor de falta de conformidad del producto y petición de reparación o cambio | `comunicacion-vendedor-falta-conformidad-producto-civ-0711` |
| CIV-0712 | Comunicación del consumidor que acepta la modificación del contrato de viaje combinado | `comunicacion-consumidor-acepta-modificacion-contrato-civ-0712` |
| CIV-0713 | Comunicación del consumidor que resuelve el contrato de viaje combinado | `comunicacion-consumidor-resuelve-contrato-viaje-civ-0713` |
| CIV-0714 | Reclamación a la aerolínea por denegación de embarque por overbooking | `reclamacion-aerolinea-denegacion-embarque-overbooking-civ-0714` |
| CIV-0716 | Comunicación al organizador o minorista de incumplimientos en la ejecución del viaje combinado | `comunicacion-organizador-minorista-incumplimientos-civ-0716` |
| CIV-0717 | Reclamación a la aerolínea por cambio de clase del pasajero en el vuelo contratado | `reclamacion-aerolinea-cambio-clase-pasajero-vuelo-civ-0717` |
| CIV-0718 | Reclamación a la aerolínea por retraso del vuelo contratado | `reclamacion-aerolinea-retraso-vuelo-contratado-civ-0718` |
| CIV-0720 | Comunicación al minorista u organizador de la cesión de la reserva de un viaje combinado | `comunicacion-minorista-u-organizador-cesion-reserva-civ-0720` |
| CIV-0723 | Reclamación extrajudicial a la operadora por defectos en el servicio de telefonía | `reclamacion-extrajudicial-operadora-defectos-servicio-civ-0723` |
| CIV-0726 | Reclamación a la aerolínea por cancelación del vuelo contratado | `reclamacion-aerolinea-cancelacion-vuelo-contratado-civ-0726` |
| CIV-0748 | Carta del comprador resolviendo la compraventa de un vehículo y reclamando cantidad | `carta-comprador-resolviendo-compraventa-vehiculo-civ-0748` |
| CIV-0760 | Carta comunicando la resolución del contrato por retraso en la construcción de las viviendas | `carta-comunicando-resolucion-contrato-retraso-civ-0760` |
| CIV-0761 | Requerimiento al comprador para otorgar la escritura de la vivienda | `requerimiento-comprador-otorgar-escritura-vivienda-civ-0761` |
| CIV-0792 | Carta de pago en que el acreedor confiesa haber cobrado la deuda | `carta-pago-acreedor-confiesa-haber-cobrado-deuda-civ-0792` |
| CIV-2553 | Requerimiento al concedente para que cumpla la opción de compra de un inmueble | `requerimiento-concedente-cumpla-opcion-compra-inmueble-civ-2553` |
| CIV-2554 | Requerimiento al concedente por incumplir la opción de compra de un inmueble inscrito | `requerimiento-concedente-incumplir-opcion-compra-civ-2554` |
| CIV-2585 | Carta al comprador que declara resuelta la venta por impago de los plazos convenidos | `carta-comprador-declara-resuelta-venta-impago-plazos-civ-2585` |
### Escritos de trámite y otros (13)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0719 | Documento de desistimiento del comprador en un contrato de compraventa | `documento-desistimiento-comprador-contrato-compraventa-civ-0719` |
| CIV-0722 | Hoja de reclamación en talleres de reparación de vehículos | `hoja-reclamacion-talleres-reparacion-vehiculos-civ-0722` |
| CIV-0725 | Ejecución de obra o instalación (contrato) | `ejecucion-obra-instalacion-contrato-civ-0725` |
| CIV-0754 | Impugnación de la jura de cuentas del abogado por partidas indebidas | `impugnacion-jura-cuentas-abogado-partidas-indebidas-civ-0754` |
| CIV-0759 | Documento de resolución por mutuo acuerdo de una compraventa de inmueble | `documento-resolucion-mutuo-acuerdo-compraventa-inmueble-civ-0759` |
| CIV-0776 | Autorización notarial para el uso de un vehículo | `autorizacion-notarial-uso-vehiculo-civ-0776` |
| CIV-0814 | Documento de reconocimiento de deuda con aplazamiento de pago | `documento-reconocimiento-deuda-aplazamiento-pago-civ-0814` |
| CIV-0854 | Escrito del demandante frente a la alegación de un crédito compensable por el demandado | `escrito-demandante-frente-alegacion-credito-civ-0854` |
| CIV-2568 | Documento sencillo de dación en pago de una deuda | `documento-sencillo-dacion-pago-deuda-civ-2568` |
| CIV-2569 | Documento privado de reconocimiento de deuda | `documento-privado-reconocimiento-deuda-civ-2569` |
| CIV-2573 | Documento de participación en un número de lotería entre depositario y portador | `documento-participacion-numero-loteria-entre-civ-2573` |
| CIV-2608 | Dación en pago en documento privado sometida a una condición suspensiva | `dacion-pago-documento-privado-sometida-condicion-civ-2608` |
| CIV-2609 | Elevación a público de una compraventa privada con un otorgante fallecido, interviniendo su viuda | `elevacion-publico-compraventa-privada-otorgante-civ-2609` |
