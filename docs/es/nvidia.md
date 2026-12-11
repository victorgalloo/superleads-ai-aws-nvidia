# NVIDIA

[English](../en/nvidia.md) · [Volver al README](../../README.es.md)

SuperLeads solicitó entrar a **NVIDIA Inception** el 1-oct-2026 y fue aceptada el 8-oct-2026. La meta es poder decir,
con verdad, «entrenamos nuestra propia IA de admisiones sobre NVIDIA», y servirla en AWS.

## Lo que usamos hoy de NVIDIA

| Tecnología de NVIDIA | Cómo la usamos |
|---|---|
| **Nemotron 3.5 Lightning 30B-A3B** (BF16) | Modelo base de todos los entrenamientos (LoRA v3, v4, v5). Mezcla de expertos híbrida con ~3B parámetros activos por token: calidad de modelo grande con costo de modelo chico |
| **Nemotron 3.5 Lightning 30B-A3B NVFP4** | Checkpoint cuantizado para inferencia por lotes del modelo sin entrenar en una sola L40S (ml.g6e.2xlarge, ~$2.80 USD/h de lista) |
| **NeMo AutoModel 26.08** (contenedor NGC) | Framework del LoRA: FSDP2, activation checkpointing, atención con Transformer Engine, cargador de chats de agente con manejo del razonamiento. Copiado de NGC a Amazon ECR para SageMaker |
| **Transformer Engine, kernels de Mamba** | Verificados dentro del contenedor antes del primer job pagado |
| **NVIDIA L40S** (ml.g6e.2xlarge / 12xlarge) | Todo el entrenamiento e inferencia facturados: 24.1 horas de instancia con GPU |
| **NVIDIA H100** (ml.p5.4xlarge) | Pedida como segundo carril en cada carrera por capacidad; nunca hubo capacidad en 4 intentos |
| **Modo de razonamiento de Nemotron** | Maestro en la destilación v5: razonar bajó los datos inventados de ~20% a ~7% |

```mermaid
flowchart LR
  NGC[NGC: NeMo AutoModel 26.08] --> ECR[Amazon ECR]
  HF[Nemotron 3.5 Lightning<br/>pesos BF16 y NVFP4] --> SM
  ECR --> SM[Jobs de SageMaker<br/>L40S]
  SM --> T[Maestro: Nemotron razonando<br/>+ harness, 2,496 turnos]
  T --> SFT[1,200 ejemplos filtrados]
  SFT --> LORA[LoRA r16, 300 pasos<br/>4x L40S, FSDP2]
  LORA --> MERGE[Modelo unido en S3]
  MERGE --> VLLM[Inferencia por lotes vLLM<br/>examen de 300 turnos]
```

## Cadena de entrenamiento solo NVIDIA

Maestro, alumno y las fichas que se usan como contexto de entrenamiento son **todos Nemotron**. Así los pesos
entrenados no llevan salidas de modelos de terceros (los términos de Anthropic no permiten usar respuestas de Claude o
Fable para entrenar otro modelo sin permiso por escrito), y el resultado es una historia NVIDIA de punta a punta.

## Resultados sobre Nemotron, uno por línea

- Nemotron sin entrenar + nuestro harness ya le gana a la IA de admisiones que usan hoy las escuelas: **5.8–6.5
  contra 4.2–4.8**.
- Razonando: **7.3** (juez 1). Entrenado v5 contestando al instante: **7.2**, con **~1/20 de los tokens**.
- Entrenado v5 razonando: **7.4** (juez 1) / **6.7** (juez 2), **0% de precios**, invita a la visita en 90–92%.
- La distancia con el mejor modelo cerrado (Fable 5.2: 8.2 con el juez 2) es de ~1.5 puntos; las palancas para cerrarla
  son mejores fichas, un maestro más fuerte y un modelo NVIDIA más grande (ver el plan).

## El agente de operaciones dentro de NVIDIA OpenShell, con Nemotron (desde el 8 de diciembre de 2026)

Un perfil de Constanza, nuestro agente de operaciones (hecho sobre Hermes Agent, de código abierto), ya corre dentro
de un sandbox **NVIDIA OpenShell**, con **Nemotron 3 Super 120B** como modelo.

| Pieza | Qué corre |
|---|---|
| Sandbox | NVIDIA OpenShell v0.1.9 (driver de Docker) en nuestro servidor de Amazon EC2, con el plugin de OpenShell para Hermes Agent v0.23.6 |
| Modelo | Nemotron 3 Super 120B en Amazon Bedrock (us-east-1), pagado con los créditos de AWS Activate que llegaron por Inception |
| Puente | Un punto de acceso local compatible con OpenAI delante de Bedrock. El sandbox no puede usar el SDK de AWS, así que la llave que entra es un sustituto que solo vale en esa dirección local |
| Política | Sin salida a internet desde el sandbox; los archivos de llaves del perfil están en la lista de negados de la política |

**Comprobado el primer día (8 de diciembre de 2026):**

- Un comando de terminal corrió dentro del contenedor: la respuesta traía el producto de dos números elegidos para esa
  corrida y el nombre del propio contenedor, y el registro de eventos del agente mostró la llamada a la terminal.
- Una petición desde el sandbox a un sitio de fuera quedó bloqueada y en lista para que el operador la aprobara o la
  rechazara. La rechazamos.
- En la primera prueba el modelo contestó un «ejecuta este comando» **sin llamar a la herramienta** y escribió una
  salida creíble. Desde entonces cada comprobación lee los eventos de herramientas, nunca solo el texto.

**Trabajo diario: una sombra de nuestro vigía de repositorios en tendencia de GitHub.** La rutina de producción
(Claude en Bedrock) lee los repositorios en tendencia del día y avisa solo cuando uno mejora una pieza concreta de lo
nuestro. La lista es texto escrito por desconocidos, y por eso conviene leerla dentro de un sandbox sin llaves y sin
red. Cada mañana Nemotron juzga la misma lista dentro de OpenShell y un script compara los dos veredictos. No cambia
nada en producción.

| Día | Repositorios | Mismo veredicto | Avisos de producción | Avisos de Nemotron | En común | Tiempo | Costo de lista |
|---|---|---|---|---|---|---|---|
| 8 dic 2026 | 29 | 28 (96.6%) | 1 | 0 | 0 | 1.2 s | $0.002 |
| 9 dic 2026 | 21 | no válido: el modelo nombró un repositorio que no venía en la lista | 0 | 2 | 0 | 19.1 s | $0.002 |
| 10 dic 2026 | 20 | 19 (95.0%) | 0 | 1 | 0 | 7.7 s | $0.002 |
| 11 dic 2026 | 24 | 23 (95.8%) | 1 | 0 | 0 | 3.8 s | $0.002 |

Lectura escrita antes de contar: tras 14 días válidos, Nemotron puede tomar el primer filtro de esta rutina si marca
al menos 2 de cada 3 repositorios que producción avisó y agrega como máximo un aviso propio por semana. Van 3 días
válidos de 14: Nemotron atrapó 0 de los 2 avisos de producción y agregó 1 propio. Hoy no llega a la lectura; con 11
días por delante todavía no decide nada.

## Cómo usamos Inception, y el plan

**Usado hasta hoy:** la membresía y el posicionamiento («entrenado por SuperLeads sobre NVIDIA»); los modelos abiertos
y los contenedores NGC de NVIDIA; los **$10k USD en créditos AWS Activate Portfolio** del catálogo de beneficios de
Inception (pedidos y aprobados en oct 2026; con ellos se financia el trabajo en AWS de este repositorio); 20 códigos de
capacitación NVIDIA DLI. **Solicitado:** el piloto de $1,000 USD en créditos de Brev para miembros de Inception (nov
2026). **Todavía no usamos** créditos de DGX Cloud ni NIM, ni el soporte técnico de NVIDIA. Es cuenta honesta, no queja: primero había que tener resultados.

**Lo que le pediríamos a NVIDIA después:**

1. **Guía técnica** de Nemotron para conversaciones de clientes en español de México: LoRA contra fine-tune completo
   en MoE, control del presupuesto de razonamiento y si servir en NVFP4 un modelo con LoRA unido conserva la calidad.
2. **Acceso a GPU** (DGX Cloud o créditos vía AWS) para: un Nemotron más grande como maestro y alumno, un piloto de 3
   meses con el modelo siempre encendido, y reconocimiento de voz sobre 621 horas de llamadas.
3. **NIM** para servir el modelo entrenado detrás de un endpoint compatible con OpenAI en AWS, en lugar de nuestros jobs
   solo por lotes con vLLM.
4. **Voz**: ASR de NVIDIA (familia Parakeet / Canary) sobre audio telefónico en español y luego un agente de voz que
   agende visitas.
5. **Guardrails**: comparar nuestra guardia en código con NeMo Guardrails para las políticas de precios y becas.
6. **Comarketing**: un caso de estudio de IA educativa en LATAM sobre Nemotron y AWS, cuando el piloto tenga resultados.

El costo de cada experimento está en [Plan y solicitud de créditos](roadmap-and-credits-ask.md).
