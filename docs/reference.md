# Explorer robot

## What it is

An open guide to the degree thesis **"Navegación y exploración autónoma de interiores utilizando un robot móvil de tracción diferencial"** (autonomous indoor navigation and exploration with a differential drive mobile robot), by Sebastián Valderas Neculqueo, with advisor Patricio Galarce Acevedo. Electronic Civil Engineering, Universidad Tecnológica Metropolitana (UTEM), 2026. It explains the thesis chapter by chapter, with interactives, figures and fallbacks that can be read without JavaScript.

- Site: https://svn11x.github.io/tesis_explain/
- Thesis PDF: https://github.com/SVN11X/tesis_explain/releases/tag/tesis-final

## For whom

For the examining committee, for people who want to understand the work without reading the 152 pages of the document, and for whoever wishes to reuse the interactives or the data under the license below.

## Status

**In the defense process. The thesis is not approved yet.** The guide follows the October 2026 version of the document. The figures may change after the defense, and this platform does not decide academic conclusions. The status is kept in `public/datos/academico.json`.

The figures and drawings of the robot come from the thesis and are cited with their section, table or figure. The interactives carry the label **Datos de la tesis** (data of the thesis) when they show measurements, and **Interactivo** or **Ilustrativo** (illustrative) when they use sample data.

## Accessibility

The light and dark themes, reduced motion, keyboard navigation and the fallbacks without JavaScript are checked. The automatic checks and the visual review are not a full WCAG 2.2 AA certification and do not replace tests with screen readers. The detail is in the [editing guide](guia-de-edicion.md) (in Spanish).

## Use and development

It requires Node.js 24 and Python 3.11.

```bash
npm ci
npm run dev
```

Open `http://localhost:4321/tesis_explain/`.

The three voice files over 5 MB are not in git: the publication downloads them and verifies their hashes. To try dictation locally, get them with `python scripts/descargar_voz.py`.

To build and test:

```bash
python -m pip install -r scripts/requisitos.txt
npm run build
python scripts/verificar_sitio.py
npm test
```

- `npm run build` compiles with Astro into `dist/` and then runs `scripts/indice.py`, which generates the search index.
- The browser tests (`python tests/navegador*.py`) need `playwright` and a previous build, because they serve `dist/`.
- The manual tools, such as `scripts/modelo_robot.py`, use `scripts/requisitos-opcionales.txt`.
- The full list of checks and tests is in the [editing guide](guia-de-edicion.md).
- `npm run check` checks the Svelte types and `npm run test:lidar` tests only the LiDAR.
- Every commit on `main` publishes `dist/` with `.github/workflows/pages.yml`.

## Structure

```
├── public/      pages of the guide, css/, js/, img/, fuentes/ (fonts), datos/ (data), descargas/ (downloads), modelos/ (models), voz/ (voice)
├── src/         front page and laboratories (Astro, Svelte, TypeScript, Three.js)
├── scripts/     generators, checks and tools
├── tests/       Node and browser tests
├── servicio/    helper service of the site
├── docs/        documentation, decisions and history
└── dist/        compiled output, not versioned
```

## Documentation

- [Editing guide](guia-de-edicion.md): design, explanations by chapter, how to edit, tests and laboratory.
- [How it works](how-it-works.md) and [goals](goals.md).
- [Decisions](decisiones.md) and [academic report](informe-academico.md).
- [Technical report](informe-tecnico.md), with the earlier ones and the audits in [docs/historial/](historial/).
- [Experience and performance of the previous version](historial/experiencia-version-anterior.md).

## How to cite

Valderas Neculqueo, S. (2026). *Navegación y exploración autónoma de interiores utilizando un robot móvil de tracción diferencial* [Degree thesis in its defense process, October 2026 version]. Universidad Tecnológica Metropolitana.

The BibTeX format is in `recursos.html#citar`.

## Licenses

The code of the site (`js/`, `css/`, `scripts/` and the structure of the HTML pages) uses the MIT license of the [LICENSE](../LICENSE) file. The texts, diagrams, photos, own figures and the tables of `datos/ensayos/` and `datos/analisis/` use CC BY 4.0, as [LICENSE-contenido.md](../LICENSE-contenido.md) details. The images of third-party products are outside that license, the fonts in `fuentes/` follow the OFL license and the Phosphor icons follow the MIT license of [LICENSE-iconos.txt](../LICENSE-iconos.txt). `modelos/robot.glb` includes models of commercial components, published with the permission of their licenses. Holder: Sebastián Valderas Neculqueo, 2026.

The image credits are in `recursos.html#creditos`.
