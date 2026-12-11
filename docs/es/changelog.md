# Bitácora de cambios

[English](../en/changelog.md) · [Volver al README](../../README.es.md)

Registro semanal del trabajo nuevo en AWS y NVIDIA. Lo más nuevo arriba. Los números salen de nuestros registros; lo
estimado se marca. Lo actualiza una rutina semanal del agente de operaciones (ver `ROUTINE.md`).

## Semana del 5 al 11 de diciembre de 2026

**Agente de operaciones**
- **Constanza dentro de NVIDIA OpenShell, con Nemotron** (8 dic): un perfil del agente de operaciones ya corre en un
  sandbox OpenShell v0.1.9 con Nemotron 3 Super 120B en Amazon Bedrock como modelo, sin salida a internet y sin llaves
  adentro. Una corrida diaria en sombra repite ahí nuestro vigía de repositorios en tendencia de GitHub y lo compara con
  producción: el primer día, mismo veredicto en 28 de 29 repositorios, pero se le fue el único aviso; 1.2 s y $0.002 a
  precio de lista. La lectura (14 días, escrita antes de contar) y las comprobaciones del primer día están en
  [NVIDIA](nvidia.md).
  Al 11 dic: 4 corridas, 3 válidas (el 9 dic el modelo nombró un repositorio que no venía en la lista, así que ese día
  no cuenta). En los 3 días válidos, mismo veredicto en 70 de 73 repositorios (95.9 %); producción dio 2 avisos y
  Nemotron 1, ninguno en común. $0.006 USD a precio de lista en total. Tabla por día en [NVIDIA](nvidia.md).

**IA de admisiones (NVIDIA + AWS)**
- **Sexto entrenamiento (v11) en SageMaker, reportado tal cual:** la receta de la v7 sobre un set nuevo. No reemplaza a
  la v7: afirmó algo sin respaldo en 24 de 674 turnos del examen contra un tope de 21 fijado antes de entrenar (nota
  +0.04 y preferida +0.15 pareadas, sin bajar). Como no cumplió ese tope, la prueba dura no se lanzó. Costo del ciclo:
  $93.85 USD a precio de lista.
- **Reparto de modelos v1, medido fuera de línea y sin gasto:** nuestro Nemotron entrenado contesta primero y Claude
  entra en datos concretos, mensajes largos o una respuesta que no pasa las revisiones del harness. Le gana al modelo
  chico solo por +0.2 a +0.3 puntos, pero queda más de 1 punto abajo de Claude solo, así que queda apagado.
- **Caché del juez en Bedrock:** para el ensayo diario en sombra, una medición de equivalencia fijada antes de correr
  (200 turnos, 3 pasadas) se cumplió y el costo por turno juzgado bajó de $0.0339 a $0.0184 USD. La caché se enciende
  solo en ese ensayo, con regreso a la petición de siempre si Bedrock la rechaza.

**Construido en público**
- **Hermes Multiplayer** (10 dic, Supabase x Claude Community Build Day, Ciudad de México): un agente para muchos
  equipos, con Auth, seguridad por fila y Realtime de Supabase; Claude orquesta y un modelo abierto hace el trabajo
  pesado, los dos en **Amazon Bedrock**, con los tokens reales guardados por cliente. Un segundo trabajador en **Rust
  sobre el SDK de Strands Agents** le deja a Claude solo dos herramientas. Probado contra el proyecto real: el usuario de
  un cliente lee 0 renglones de otro. Repo público: https://github.com/victorgalloo/hermes-multiplayer

**Números**
- SageMaker acumulado: 114 jobs, 115.9 horas facturables, $1,333.13 USD (estimado a precio de lista; ensayos diarios en sombra de la v7 y el entrenamiento v11).

## Semana del 28 de noviembre al 4 de diciembre de 2026

**IA de admisiones (NVIDIA + AWS)**
- **Nemotron 3 Super 120B en Amazon Bedrock como revisor de respaldo**: leyó 402 respuestas guardadas (134 que nuestro
  juez marca con un dato sin respaldo y 268 limpias) y dijo si cada una afirma algo sin respaldo. Marcó 61 de 134
  (45.5 %; la lectura escrita antes de correr pedía 67) y 20 de 268 limpias (7.5 %; pedía 27 o menos). No cumplió la
  lectura fijada, así que no sale reparación del harness por esta vía, y se reporta tal cual. Costo: $0.31 USD de Bedrock.
- Harness v1.9 (un piso por código para quien no es prospecto) probado en el **modo sombra** diario en días no vistos:
  pasaron 43 de 95 turnos (45.3 %, meta 50). El vigente volvió a ser el v1.8. Las decisiones se escriben antes de contar.
- Cuotas de GPU en SageMaker: AWS aprobó 6 de 7 solicitudes (H100 y L40S de entrenamiento); falta la H100 en spot.
- Candado de créditos en código: un modelo entra solo a la tarea para la que se aprobó, y solo mientras aplique crédito.

**Código abierto en AWS**
- Dos pull requests públicos más a `awslabs/agentcore-samples`: #2424 (comandos de despliegue de browser con filtro de
  dominios y proxy que corren tal cual) y #2451 (plantilla VPC de browser desplegada desde S3, por el límite de 51,200 bytes).

## Corte del 3 de diciembre de 2026

- **Consumo por servicio, ya con Cost Explorer:** $18,352 USD de uso del 13 de octubre al 3 de diciembre, cubierto con
  créditos. 88% es Claude en Amazon Bedrock (Opus 5.5 y Fable 5.2), 7% GPU de SageMaker. Tabla en
  [Uso de AWS](aws-usage.md).
- **Lo que sigue: la operación primero.** Es la carga que ya corre todos los días y la que crece con cada institución.

## Semana del 21 al 27 de noviembre de 2026

**IA de admisiones (NVIDIA + AWS)**
- Maestro nuevo: **NVIDIA Nemotron 3 Super 120B en Amazon Bedrock**, razonando, escribe las respuestas objetivo. En
  nuestro examen a ciegas (674 turnos de 21 escuelas) saca 6.99 e inventa datos en 2.4 % de las respuestas.
- **Nemotron v7** (entrenado en 4× L40S spot en SageMaker, 2,206 ejemplos, $111.73 USD de GPU): las respuestas que el
  juez marca con datos inventados bajaron a la mitad, de 6.5 % (v6) a **3.3 %**; 95 % invitan a la visita; preferida
  frente a la IA actual del CRM en 84 % de los turnos. Cumplió 3 de 4 metas escritas antes de entrenar; la nota global
  no se movió (6.9) y se reporta tal cual. GPT-6 Sol en Bedrock, con nuestro mismo harness y solo para examen, sigue
  arriba (7.7).
- Harness v1.2–v1.4: candados en código (sin precios ni becas por mensaje; los confirma un asesor) y un **modo
  sombra** diario que contesta pláticas reales sin enviarlas y compara con lo que de verdad salió.
- v8 y v9 en curso: destilación repartida en 3 regiones de Bedrock, SFT que retoma desde su último punto guardado en
  vez de empezar de cero y pares DPO filtrados en código. Metas prerregistradas antes de entrenar.
- Render 3D para nuestros videos en L40S de SageMaker (Blender Cycles + OptiX), con carrera entre g5 y g6e por capacidad.
- SageMaker acumulado: 75 jobs, 71.4 horas facturables, $787.26 USD (estimado a precio de lista).

**Agente de operaciones**
- **Candado de créditos en código**: sin crédito de AWS disponible no se llama a Bedrock ni se lanza SageMaker.
- El propio agente pidió en la consola los aumentos de cuota de GPU de SageMaker.
- Constanza en Bedrock esta semana: ~14,300 llamadas al modelo (estimado ~$830 USD a precio de lista); desde octubre
  ~47,800.
- Rutinas: 184 definidas, 140 activas.

**Código abierto sobre AWS**
- Pull requests públicos a repos de ejemplos y SDK de AWS: `awslabs/agentcore-samples` (#2413, arreglo al ejemplo de registro
  de punta a punta; #2414, arreglo al ejemplo de agente de viajes con harness) y `strands-agents/harness-sdk` (#6468), y dos más
  a Hermes Agent (#158458, #159082, este para modelos de Bedrock).

## Semana del 16 al 20 de noviembre de 2026

**IA de admisiones (NVIDIA + AWS)**
- Laboratorio de datos sintéticos: un mapa de 76 valores en 9 ejes (nivel, quién escribe, momento, qué pide…) más 34
  situaciones especiales, contrastado con 86,680 pláticas reales de 96 escuelas (solo conteos).
- Vuelta s1 en 1× NVIDIA L40S (SageMaker spot, $2.31 USD): 600 pláticas simuladas, 37.3% calificadas como buenas;
  las fallas principales son insistir, contestar demasiado largo y ofrecer la visita a quien no es prospecto. Set de
  entrenamiento lab-s1: 1,644 ejemplos, 27% sintético. La vuelta s2 seguía corriendo al publicar.
- Análisis nuevos de pláticas reales, solo conteos: qué aperturas y seguimientos reciben respuesta, patrones de
  precios y dónde se pierden las pláticas, al día con una extracción diaria en el servidor.
- Primer ensayo de voz en vivo con Constanza desde el tablero del equipo.
- SageMaker acumulado: 31 jobs, 25.6 horas facturables, $301.82 USD (estimado a precio de lista).

**Agente de operaciones**
- Nuestro motor comercial ya llama a Claude por Amazon Bedrock (créditos de AWS), con la API directa de respaldo y
  registro de por dónde salió cada llamada.
- Agente de prospección: prueba A/B de un modo que ejecuta código, en 20 instituciones: +19% de personas verificadas
  y -47% de costo por persona verificada.
- Constanza en Bedrock esta semana: ~16,700 llamadas al modelo (estimado ~$930 USD a precio de lista); desde octubre,
  ~33,500 llamadas.
- Rutinas: 125 definidas, 97 activas.
- Tres pull requests públicos al proyecto abierto Hermes Agent (arreglos del gateway y de texto a voz).

**Visibilidad**
- **18-nov:** Publicado el caso en LinkedIn (en X desde el 17-nov).

## Semana del 9 al 13 de noviembre de 2026

**Créditos y programas**
- Documentamos los $10k USD en créditos AWS Activate Portfolio obtenidos por NVIDIA Inception (oct 2026) y el siguiente nivel que pedimos (AWS Credits for AI Startups, con nuestro Account Manager de AWS).
- Solicitamos el piloto de créditos de NVIDIA Brev para miembros de Inception.
- Reunión con AWS Startups agendada para el 20 nov 2026.

**IA de admisiones sobre NVIDIA Nemotron (SageMaker + Bedrock)**
- Se armó el corpus anonimizado en S3: 1.3M mensajes de chat, 86 mil prospectos, 80 escuelas (~193 GB con checkpoints).
- Fichas por escuela (precios y becas fuera, en código); las de entrenamiento las escribe Nemotron en GPU.
- Harness (reglas + ficha + guardia en código + un reintento) y examen a ciegas de 300 turnos en 6 escuelas apartadas.
- Cinco iteraciones: LoRA v3 y v4 (peor que sin entrenar, quedan como lección), harness v0 y v1, y **destilación LoRA
  v5: 7.2 contestando al instante contra 6.5 sin entrenar (juez 1), 7.4 razonando, 0% de precios**.
- Segundo juez, más estricto (Opus 5.5), y Fable 5.2 como referencia: Fable 8.2, Sonnet 7.8, Nemotron v5 6.7, IA actual
  del CRM 4.2.
- Análisis de todas las conversaciones cerradas (solo conteos): 48% de los prospectos escriben fuera de horario;
  invitar a la visita va con 2.4 veces más citas dentro de la misma escuela.
- Citas reales: 354,602 leads en 101 escuelas; agenda el 2.8%.
- Página en vivo del avance para el equipo, con buzón de ideas que contesta el agente.
- SageMaker: 29 jobs, 24.8 horas facturables, $299.51 USD (estimado a precio de lista). Bedrock del laboratorio:
  11,957 llamadas.

**Narrativa (13-nov)**
- **13-nov:** la vitrina ahora abre con la misión y la historia de crecimiento de SuperLeads (~100 instituciones, 100%
  bootstrapped, gente y know-how en admisiones), una sección «Crecer junto con AWS», Constanza (nuestra IA y futuro
  harness de admisiones) y las llamadas como siguiente línea de crecimiento (transcripción, analítica, agentes de voz;
  plan con estimaciones).

**Agente de operaciones**
- Vigía del entrenamiento (cada 15 min) con avisos por WhatsApp; sonda de disponibilidad de modelos en Bedrock (cada 3 h).
- El tablero del agente cambió de nombre y quedó detrás del inicio de sesión único; instrucciones por texto o nota de voz.
- Se creó la rutina semanal de esta vitrina (este repositorio).
- Cuatro rutinas nuevas (ya son 71 definidas, 54 activas): respuestas a comentarios en nuestros perfiles sociales tres
  veces al día, seguimiento con nuestro equipo de cuenta de AWS antes de la reunión del 20-nov, una publicación
  programada que anuncia esta vitrina (17-nov) y esta actualización semanal.
- Semana en Bedrock: 444 sesiones, 8,941 llamadas al modelo, ~$468 USD a precio de lista (estimación del propio agente).

**Productos**
- El inicio de sesión único ya cubre cinco apps internas: tablero del agente, página de avance del entrenamiento, el
  diagnóstico Rayos X de inscripciones, una bitácora y una app de contexto compartido.
- Sitio web: el caché en el borde quitó esperas de hasta 3.8 s en la primera carga de las páginas alojadas en el CRM;
  16 páginas débiles se unieron a su página principal; guías nuevas de admisiones y una sección de 20 preguntas
  escrita para respuestas de IA.
- Propuestas: revisión de salud del dominio remitente y reintentos ante el límite de envío de correo; cada propuesta
  tiene un asesor asignado que se entera del envío, la apertura y la firma.
- El producto de investigación de prospectos, el anonimizador del censo del CRM y el arnés de entrenamiento entraron a
  control de versiones (solo código; los datos quedan fuera).

## Semana del 2 al 6 de noviembre de 2026

- **3-nov:** el agente de operaciones pasó de una laptop a un EC2 m7i.2xlarge en mx-central-1, encendido 24/7 con
  Claude Opus 5.5 en Bedrock.
- Las rutinas de contenido, SEO, señales comerciales y supervisión se mudaron al servidor.

## Octubre de 2026

- **1-oct:** solicitud a NVIDIA Inception. **8-oct:** aceptados.
- Bedrock quedó como proveedor de modelos del agente de operaciones.
