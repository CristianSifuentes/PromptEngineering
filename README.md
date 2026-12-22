# Arquitectura de Prompting y Plantillas Paramétricas (Context Ingestion Spec)

> **Modo de uso:** Documento de referencia canónico para repositorios técnicos y pipelines de ingesta contextual (RAG, *system prompts*, agentes autónomos tipo Claude Code). Combina taxonomía de *prompt engineering*, topología de atención/espacio latente, isomorfismos de regulación biológica y contratos de compilación de plantillas.

---

## 1. Tesis Central y Marco de Referencia

Un *prompt* no es una frase aislada: es un **programa declarativo de colapso de incertidumbre** sobre una distribución condicional $P(Y \mid X, \Theta)$. Las **plantillas paramétricas** funcionan como **genotipos ejecutables** (especificaciones invariantes con *loci* variables) que, al ser instanciadas con un entorno $\mathcal{E}$ (variables, restricciones y memoria), producen un **fenotipo textual** (el *output* operativo).

En el curso base, el tránsito desde fundamentos hacia plantillas de uso diario (p. ej., correos de seguimiento comercial con variables `{{cliente}}`, `{{empresa}}`, `{{fecha}}`, `{{notas}}` y cotas de salida de 150–200 palabras) se formaliza aquí como un **compilador semántico en cuatro capas**:

1. **Topología de Representación:** Atención, geometría vectorial y horizonte de contexto.
2. **Operadores de Inferencia:** *Zero-shot*, *few-shot*, *self-consistency* y *chain-of-thought* (CoT).
3. **Gramática de Plantillas:** *Loci* variables, delimitadores de contexto y contratos de frontera (*output schema* / *stop conditions*).
4. **Acoplamiento Operativo:** Ejecución en entornos agénticos (p. ej., Claude Code) con trazabilidad, versionado y retroalimentación.

---

## 2. Isomorfismo Biológico: Del Genoma al Output

| Dimensión | Biología de Sistemas | Prompt Engineering | Claude Code / Agentes |
| :--- | :--- | :--- | :--- |
| **Estructura base** | Cromatina y arquitectura nuclear | Arquitectura canónica del *prompt* | `CLAUDE.md`, *system prompt*, *skills* |
| **Locus variable** | Alelos / sitios de unión | `{{variables}}` dinámicas | Parámetros de corrida, *diff*, *env* |
| **Regulación cis/trans** | Factores de transcripción y enhancers | Rol, tarea, *few-shot*, CoT | *Hooks*, permisos, subagentes |
| **Restricción fenotípica** | Homeostasis / límites metabólicos | Longitud, formato, tono, cero relleno | *Max tokens*, *tests*, *linters*, *exit codes* |
| **Deriva y ruido** | Mutación / decoherencia transcripcional | Alucinación / *lost in the middle* | *Context rot*, bucles de herramienta |
| **Selección** | Aptitud (*fitness*) en nicho | Evaluación, *self-consistency* | CI/CD, *evals*, *rollback* |

---

## 3. Arquitectura de Flujo (Diagrama de Sistema)

```mermaid
flowchart TB
    subgraph ENV["Entorno / Nicho Operativo"]
        V["Variables Dinámicas<br/>{{cliente}}, {{empresa}}, {{fecha}}, {{notas}}"]
        CTX["Corpus / Ventana Larga<br/>Documentos, Logs, Repositorio"]
    end

    subgraph GEN["Genotipo: Plantilla Paramétrica"]
        R["Rol / Operador Latente"]
        T["Tarea / Función Objetivo"]
        D["Delimitadores de Contexto"]
        C["Restricciones de Frontera<br/>(150-200 pal., sin meta-texto)"]
    end

    subgraph LAT["Espacio Latente & Inferencia"]
        ATT["Mecanismo de Atención<br/>y Geometría Vectorial"]
        OP["Operadores: Zero / Few-Shot<br/>CoT / Self-Consistency"]
    end

    subgraph EXEC["Ejecución / Agente (Claude Code)"]
        COMP["Compilador de Contexto"]
        GATE["Compuerta de Validación<br/>Tono, Estructura, Formato"]
        OUT["Fenotipo / Artifact Final"]
    end

    V --> COMP
    CTX --> ATT
    R & T & D & C --> COMP
    COMP --> ATT --> OP --> GATE --> OUT
    OUT -. "Telemetría / Drift<br/>(Ajuste de Voz o Locus)" .-> GEN
```

---

## 4. Secuencia de Compilación y Colapso de Contexto

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Operador / Pipeline
    participant Spec as Plantilla (Genotipo)
    participant Binder as Enlazador de Variables
    participant Engine as Modelo (Atención + CoT)
    participant Guard as Filtro de Frontera

    Caller->>Spec: Seleccionar plantilla por dominio
    Caller->>Binder: Inyectar payload (variables + contexto)
    Binder->>Spec: Resolver loci {{var}} y aislar bloques
    Spec-->>Engine: Prompt compilado + restricciones negativas
    Note over Engine: Proyección en espacio vectorial;<br/>ponderación selectiva de tokens
    alt Régimen Zero/Few-Shot
        Engine->>Engine: Muestreo directo / análogo
    else Régimen CoT / Self-Consistency
        Engine->>Engine: Trayectorias latentes -> Consenso
    end
    Engine->>Guard: Borrador candidato
    Guard->>Guard: Verificar longitud, estructura y ausencia de meta-notas
    alt Cumple contrato
        Guard-->>Caller: Output final listo para consumo
    else Deriva de tono o formato
        Guard-->>Caller: Señal de ajuste (re-parametrizar voz/estructura)
    end
```

---

## 5. Especificación Formal de los Pilares

### 5.1 Geometría Latente y Atención
* **Principio:** El *prompt* actúa como un vector de consulta que repondera subespacios semánticos. La ambigüedad léxica amplifica la varianza del muestreo.
* **Regla de ingesta:** Separar *señal normativa* (rol, tarea, restricciones) de *materia prima* (datos variables) mediante delimitadores explícitos para minimizar interferencia atencional.

### 5.2 Taxonomía de Operadores
* **Zero-Shot:** Colapso directo desde priors; óptimo para tareas canónicas de baja ambigüedad.
* **Few-Shot:** Anclaje distribucional mediante ejemplos; funciona como calibración empírica de estilo y esquema.
* **Chain-of-Thought (CoT):** Descomposición secuencial del espacio de búsqueda; útil cuando la transición estado-a-estado no es lineal.
* **Self-Consistency:** Muestreo multi-trayectoria y agregación por consenso; reduce errores estocásticos en razonamiento.

### 5.3 Ventanas de Contexto Largas (Anti-Alucinación)
* **Patrón de mitigación:** Jerarquización (índice/resumen $\rightarrow$ anclas $\rightarrow$ evidencia), anclaje explícito de restricciones cerca del punto de decodificación y rechazo explícito de información ausente.

### 5.4 Anatomía de una Plantilla Reutilizable
1. **Identidad / Rol:** Define el prisma estilístico y el sesgo profesional.
2. **Función / Tarea:** Especifica la transformación esperada (p. ej., síntesis + acuerdos + próximos pasos).
3. **Loci Paramétricos:** Variables tipadas y delimitadas (`{{variable}}`).
4. **Contrato de Salida (*Boundary Spec*):** Cotas cuantitativas (p. ej., 150–200 palabras), topología obligatoria (asunto, saludo, cierre) y exclusión de meta-comentarios.

---

## 6. Matriz de Ingesta para Claude Code y Repositorios

Cuando este archivo se use como fuente de contexto en un repositorio con agentes (p. ej., `CLAUDE.md`, *skills* o *prompts* de sistema):

* **No copiar como dogma:** Tratar el contrato de tono (formalidad, cortesía, estructura) como un parámetro mutable por *branch* o perfil de organización.
* **Separar *Data Plane* y *Control Plane*:** Mantener las notas de reunión o *diffs* fuera del bloque de instrucciones normativas.
* **Acoplar a verificadores:** Complementar las restricciones textuales (extensión, ausencia de notas) con comprobaciones deterministas cuando el *output* alimente automatizaciones.
* **Trazabilidad de deriva:** Registrar qué variable o restricción causó un cambio de *output* (observabilidad de *prompt* como código).

---

## 7. Esquema Abstracto de Plantilla (Formato Canónico)

```yaml
template_id: follow_up_email_v1
epistemic_role: "Asistente de redacción comercial (claro, conciso, respetuoso)"
objective: "Redactar correo post-reunión con resumen, acuerdos y próximos pasos"
loci:
  - client_name
  - company_name
  - meeting_date
  - meeting_notes
context_isolation: delimited_blocks
constraints:
  length_words: [150, 200]
  structure: [subject, greeting, gratitude, agreements_next_steps, sign_off_placeholder]
  tone: [simple, direct, cohesive, courteous]
  output_policy: "ONLY_FINAL_EMAIL_NO_META_NOTES"
adaptation_hooks:
  - voice_calibration
  - formality_level
  - structural_overrides
```
