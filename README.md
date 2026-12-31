[Read this page in English](README.en.md)

# Robot explorador

Una guía abierta para entender una tesis sobre un robot que recorre solo un lugar y dibuja su plano.

**[Abrir la guía](https://svn11x.github.io/tesis_explain/)**

![La portada de la guía con el título El mundo no viene con un mapa, el aviso de tesis en proceso de defensa y el robot en tres dimensiones.](docs/images/capture-home.es.svg)

## La idea en un minuto

Quieres saber cómo un robot se orienta en un lugar que no conoce. La tesis lo explica, pero leer un documento largo cuesta.

![Lees un tema corto, lo pruebas moviendo los controles y respondes preguntas difíciles.](docs/images/learn.es.svg)

1. **📖 Lee.** Cada tema parte con un resumen. El detalle se abre si lo pides.
2. **🕹️ Prueba.** Mueve los controles y mira qué cambia.
3. **❓ Practica.** Responde las preguntas difíciles sobre el trabajo.

La tesis fue **defendida y aprobada el 25 de noviembre de 2026**. El sitio todavía muestra el aviso anterior, "en proceso de defensa".

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| Tesis | El trabajo escrito con que se termina una carrera universitaria. |
| Interactivo | Un dibujo que responde cuando lo tocas o mueves. |
| Navegador | El programa con que abres páginas web. |
| Terminal | La ventana donde se dan órdenes con texto. |

## Inicio rápido

Para leer la guía basta con [abrirla](https://svn11x.github.io/tesis_explain/). Para cambiarla en tu computador necesitas [Git](https://git-scm.com/downloads), [Node.js](https://nodejs.org/) 24 y [Python](https://www.python.org/downloads/) 3.11. Escribe esto en una terminal:

```bash
git clone https://github.com/SVN11X/tesis_explain
cd tesis_explain
npm ci
npm run dev
```

Después abre `http://localhost:4321/tesis_explain/` en el navegador.

## Un paso más: qué pasa por dentro

![Las páginas y los datos se arman, GitHub los publica y tu navegador los muestra.](docs/images/how-it-works.es.svg)

Un programa arma las páginas con sus datos y GitHub publica el resultado. Casi todo se ejecuta en tu navegador. La excepción es la corrección con inteligencia artificial de la práctica oral, que usa un servicio aparte.

Las cifras del robot salen de la tesis. Cada interactivo dice si muestra datos medidos o datos de ejemplo.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Leer el documento completo | [PDF de la tesis](https://github.com/SVN11X/doc_tesis/blob/main/docs/submitted/thesis-corrected-v2.pdf) |
| Citar el trabajo, compilar y probar | [Referencia, en inglés](docs/reference.md) |
| Editar la guía | [Guía de edición](docs/guia-de-edicion.md) |
| Entender las partes del sitio | [Cómo funciona, en inglés](docs/how-it-works.md) |
| Ver para qué existe | [Objetivos, en inglés](docs/goals.md) |

## Contribuir

Informa errores o ideas con los formularios de GitHub. Las reglas para personas e IA están en [AGENTS.md](AGENTS.md).

## Licencia

Autor: Sebastián Valderas Neculqueo, Universidad Tecnológica Metropolitana. El código usa la licencia [MIT](LICENSE). Los textos y figuras propias usan [CC BY 4.0](LICENSE-contenido.md), que permite reutilizarlos citando al autor. Los [iconos](LICENSE-iconos.txt), las tipografías y las imágenes de terceros tienen sus propias condiciones.
