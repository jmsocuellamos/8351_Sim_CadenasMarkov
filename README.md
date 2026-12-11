# Cadenas de Markov y Simulación

**Grado en Ciencia de Datos e Inteligencia Artificial · Universidad Miguel Hernández de Elche**

Web del curso: **https://jmsocuellamos.github.io/8351_Sim_CadenasMarkov/**

Este repositorio contiene la web y los materiales de la asignatura *Cadenas de Markov y Simulación*. El curso enseña, cuaderno a cuaderno, a **modelizar y simular sistemas estocásticos con Python**:

- Empieza por los fundamentos de programación y la generación de variables aleatorias.
- Avanza por las **cadenas de Markov de tiempo discreto y continuo**, que son la columna vertebral del curso.
- Aplica ese aparato a **sistemas y redes de colas** simulados con SimPy.
- Termina con el **despliegue de un modelo** como aplicación web.

Cada tema es un cuaderno de Google Colab que se abre en el navegador: se lee, se ejecuta y se modifica sin instalar nada. Solo hace falta una cuenta de Google.

## Contenidos del curso

| Bloque | Nivel | Contenido |
|---|---|---|
| **A · Introducción a Python** | Básico | Sintaxis, estructuras de control y organización del código en módulos reutilizables. |
| **B · Variables aleatorias y simulación** | Básico | Fundamentos de la simulación estocástica: variables aleatorias discretas y continuas, y distribuciones derivadas. |
| **C · Cadenas de Markov** | Intermedio | CMTD y CMTC: matrices de transición, procesos de Poisson, comportamiento límite, costes, estudios de caso y ejercicios. |
| **D · Colas y sistemas** | Avanzado | Teoría de colas y simulación con SimPy: sistemas M/M/1, redes de Jackson y generalizadas, e indicadores de rendimiento (KPIs). |
| **E · Complementos** | Avanzado | Despliegue de modelos con Streamlit y su exposición desde Colab con ngrok. |

En total hay **30 cuadernos de Colab** y **9 presentaciones en PDF**.

### Competencias

- Programar en Python como herramienta de modelización.
- Simular y analizar variables aleatorias discretas y continuas.
- Construir e interpretar cadenas de Markov de tiempo discreto y continuo.
- Modelizar sistemas M/M/s/K y redes de colas, y simularlos con SimPy.
- Desplegar un modelo como aplicación web con Streamlit.
- Trabajar de forma reproducible en cuadernos de Google Colab.

## Evaluación

La asignatura sigue un modelo de **evaluación continua**:

- **Tres trabajos en grupo** (estudios de caso): variables aleatorias, cadenas de Markov y colas y sistemas. Cada trabajo se entrega con una presentación en grupo y un informe técnico.
- **Un examen oral individual** al final del curso sobre los tres trabajos.

Los criterios, la ponderación y las rúbricas están en los documentos de la carpeta `evaluacion/`. Esos documentos también se enlazan desde el apartado *Sistema de evaluación* de la web.

## Apartados de la web

1. **Sobre el curso**: objetivos y tipos de material.
2. **Competencias adquiridas**.
3. **Materiales del curso**: los cinco bloques, con buscador y filtros por tipo de recurso y por nivel.
4. **Sistema de evaluación**: sistema y criterio, características de las pruebas, rúbricas y guías de apoyo para informes y presentaciones.
5. **Profesorado del curso**.
6. **Preguntas frecuentes**.

## Estructura del repositorio

```
├── index.html      Web del curso (GitHub Pages)
├── cuadernos/      Cuadernos de Google Colab (NNN_nombre.ipynb)
├── material/       Presentaciones en PDF (NNN-pp_nombre.pdf)
├── evaluacion/     Documentos del sistema de evaluación y guías (PDF)
└── .nojekyll       Indica a GitHub Pages que publique los ficheros tal cual
```

El número `NNN` de cada fichero es el código del tema y marca el orden recomendado. Dentro de cada bloque se sigue primero la teoría, después los estudios de caso y por último los ejercicios.

## Cómo usar los cuadernos

1. En la web, pulsa **Abrir en Colab** en el cuaderno que quieras.
2. El cuaderno se abre directamente desde este repositorio.
3. Antes de modificarlo, usa **Archivo → Guardar una copia en Drive** y trabaja siempre sobre tu copia. Si no lo haces, tus cambios no se guardan.

## Cómo añadir o actualizar materiales

1. Sube el fichero a su carpeta (`cuadernos/`, `material/` o `evaluacion/`) siguiendo la convención de nombres.
2. En `index.html`, busca el bloque `const MODULOS` y añade una línea en el bloque que corresponda:
   - Cuaderno Colab: `{"cod": "XX", "titulo": "...", "ruta": "cuadernos/XXX_nombre.ipynb"}`
   - Presentación PDF: `{"cod": "XX-pp", "titulo": "...", "ruta": "material/XXX-pp_nombre.pdf"}`
3. Guarda los cambios. GitHub Pages actualiza la web en uno o dos minutos.

## Profesorado

**Javier Morales**. Departamento de Estadística, Matemáticas e Informática, Universidad Miguel Hernández de Elche. Área de Estadística e Investigación Operativa.
[ORCID 0000-0002-7814-5176](https://orcid.org/0000-0002-7814-5176)

Material desarrollado por los equipos de trabajo de [IA4LEGOS](https://ia4legos.umh.es/).

## Licencia

El código de este repositorio se distribuye bajo la licencia [GNU GPL v3](LICENSE). Los cuadernos indican en su cabecera la licencia de su contenido (CC BY-SA 4.0).
