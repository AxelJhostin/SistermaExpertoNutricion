# Serena Costa — Sistema Experto de Nutrición

## Marca y dirección visual (propuesta)

**Nombre:** Serena Costa  
**Tagline:** Nutrición clínica con calma costera  
**Enfoque:** Consultorio para profesionales en Ecuador, con prioridad en hábitos y cocina de **Manabí**.

**Look clínica serena:**
- Paleta: teal profundo, espuma marina, verde hoja suave, grafito cálido
- Tipografía: Fraunces (display) + Figtree (UI)
- Atmósfera: degradados suaves y textura de bruma costera (sin kitsch tropical)
- Flujo: recorrido guiado, una decisión clara por pantalla

> Confirma o ajusta el nombre/tagline antes de pasar a Astro.

## Objetivo

Herramienta para una nutricionista: gestionar pacientes, registrar medidas, aplicar un sistema experto (reglas) que genere plan semanal + educación alimentaria, y visualizar avance con métricas y proyección. Impresión PDF del plan completo.

## Usuarios

- Primario: nutricionista (consultorio)
- Secundario: paciente (consume el PDF / recomendaciones; app paciente = fase futura)

## Criterios de éxito (MVP)

1. Alta de paciente + historial de consultas
2. Cuestionario experto → plan semanal local (Manabí/Ecuador)
3. Métricas completas por capas (IMC, IGC, magra, agua, ICC/ICT, BMR/TDEE…) + gráficos/simulación
4. PDF imprimible: semana, restricciones, “por qué”, **comparativa de avance**
5. Persistencia local (localStorage) hasta migrar a Supabase
6. Prototipo HTML/CSS validado → luego Astro + Vercel
7. Agenda con citas de 1 hora

## Arquitectura (fases)

```
Fase 0  design-prototype/     ← HTML+CSS (ahora)
Fase 1  Astro + TypeScript    ← UI real + localStorage
Fase 2  Motor de reglas       ← sistema experto híbrido (reglas primero)
Fase 3  PDF (print CSS / lib) ← export educativo
Fase 4  Supabase + auth       ← cuando exista backend
Fase 5  IA opcional           ← afinar recomendaciones (híbrido)
```

### Módulos previstos (Astro)

| Módulo | Responsabilidad |
|--------|-----------------|
| `patients` | CRUD pacientes, perfil, alergias |
| `agenda` | Calendario, citas de 1 hora |
| `consultations` | Medidas, objetivos, historial |
| `expert` | Motor de reglas + plantillas Manabí |
| `plans` | Plan semanal, restricciones, “por qué” |
| `metrics` | IMC, IGC, tendencias, simulación (vía paciente) |
| `pdf` | Vista imprimible (plan + comparativa de avance) |
| `storage` | Adapter local → luego Supabase |

### Flujo principal

```mermaid
flowchart LR
  Login --> Dashboard
  Dashboard --> Pacientes
  Dashboard --> Agenda
  Pacientes --> Perfil
  Pacientes --> Avance
  Pacientes --> Agenda
  Agenda --> Reserva1h
  Perfil --> NuevaConsulta
  NuevaConsulta --> Cuestionario
  Cuestionario --> MotorReglas
  MotorReglas --> PlanSemanal
  PlanSemanal --> PDF
  Avance --> PDF
```

## Sistema experto (híbrido)

**Ahora:** motor de reglas + plantillas locales (determinista, explicable).  
**Después:** capa IA opcional para afinar textos/variantes sin reemplazar las reglas base.

### Principios clínicos del motor (MVP)

- Pirámide “invertida” / enfoque actual: priorizar **proteínas de calidad** y **grasas buenas**; carbohidratos refinados y azúcares al mínimo; fibra y vegetales con timing útil.
- Adaptación **ecuatoriana / Manabí**: pescado, maní, plátano, yuca, coco, legumbres locales; sustituir patrones típicos (exceso de arroz/fritura/refresco) con alternativas explicadas.
- Cada recomendación incluye: **qué**, **cuándo**, **qué reemplaza**, **por qué en el cuerpo**.

## Evaluación nutricional completa (modelo de datos)

Principio: **nada es obligatorio salvo lo mínimo útil**. Mientras más mida la profesional, más indicadores e interpretaciones se desbloquean.

### Capas de captura

| Capa | Qué se captura | Qué desbloquea |
|------|----------------|----------------|
| **A · Mínimo** | Peso, talla, edad, sexo, objetivo, alergias, hábitos | IMC + clasificación, peso ideal estimado, BMR/TDEE básico |
| **B · Circunferencias** | Cintura, cadera, cuello, brazo, muslo, pantorrilla | ICC (cintura/cadera), ICT (cintura/talla), riesgo metabólico, IGC método Navy |
| **C · Pliegues** | Tríceps, bíceps, subescapular, suprailiaco, abdominal, muslo | IGC por densitometría estimada (Durnin–Womersley / Jackson–Pollock + Siri) |
| **D · BIA** | % grasa, masa muscular, agua, masa ósea, MB del aparato | Valores prioritarios de composición (si hay báscula/impedancia) |
| **E · Clínica / estilo** | Actividad, sueño, estrés, PA, glucosa, meds, GI, embarazo | Ajuste de TDEE, alertas, personalización del experto |

### Indicadores derivados (motor `metrics`)

- **IMC** = peso / talla² + categoría OMS  
- **% grasa (IGC)** — prioridad: BIA → pliegues → Navy → Deurenberg (IMC+edad+sexo)  
- **Masa grasa (kg)** = peso × IGC  
- **Masa libre de grasa / magra (kg)** = peso − masa grasa  
- **Masa muscular** — BIA directa o estimación a partir de magra  
- **Agua corporal total (TBW)** — BIA o fórmulas Watson/Hume (peso+talla+edad+sexo)  
- **ICC / ICT** + riesgo abdominal  
- **BMR** Mifflin-St Jeor · **TDEE** × factor actividad  
- Series temporales + % vs consulta anterior · simulación si hay ≥2 visitas

### Completitud

UI muestra barra “riqueza de datos” (ej. 35% → 80%). Más completitud = más tablas en Avance/PDF y mejor contexto para el motor de reglas.

### Meta compartida (incentivo)

Nutricionista + paciente acuerdan una meta (peso y/o IGC + fecha guía opcional).  
Progreso = `(inicio − actual) / (inicio − meta)` en % (ajustado al sentido de la métrica).  
Se muestra en ficha, Avance (anillo + línea meta en gráficos) y PDF para motivar sin obsesionar.

## Datos del paciente (mínimo)

- Identidad, edad, sexo, actividad
- Medidas capa A (peso/talla); resto opcional por capas B–E
- Objetivo: perder / mantener / ganar / salud metabólica
- Preferencias, aversiones, alergias, religión/cultura alimentaria
- Respuestas del cuestionario experto
- Historial por consulta → series temporales

## Prototipo de diseño (`design-prototype/`)

Pantallas estáticas para validar UX/UI antes de Astro.

**Navegación (limpia):** Inicio · Pacientes · Agenda · Consulta  
**Contextual:** Avance (desde paciente), PDF, WhatsApp, resumen 1 min  
**Responsive:** bottom nav móvil + sidebar desktop

1. `index.html` — landing artística (qué es, funciones, recorrido)
2. `login.html` — acceso profesional
3. `dashboard.html` — consultorio
4. `pacientes.html` — listado + acciones
5. `paciente.html` — ficha + meta + composición
6. `avance.html` — gráficos numéricos + simulación
7. `agenda.html` — citas 1h + avisar WA
8. `consulta.html` — evaluación por capas
9. `cuestionario.html` — experto
10. `plan-semanal.html` — plan + resumen 1 min
11. `pdf-preview.html` — imprimir / WA / copiar

## Stack objetivo (post-prototipo)

- Astro + TypeScript
- CSS modular (mismo design system del prototipo)
- localStorage (adapter)
- Deploy: GitHub → Vercel
- PDF: `@media print` + plantilla dedicada (luego lib si hace falta)

## Fuera de alcance MVP

- App del paciente
- Multi-nutricionista / roles avanzados
- IA generativa en producción
- Facturación / agenda completa
