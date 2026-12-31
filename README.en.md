[Lee esta página en español](README.md)

# Explorer robot

An open guide to understand a thesis about a robot that goes through a place by itself and draws its floor plan.

**[Open the guide](https://svn11x.github.io/tesis_explain/)**, written in Spanish.

![The front page of the guide, in Spanish, with its title, the notice that the thesis is still in its defense process and the robot in three dimensions.](docs/images/capture-home.en.svg)

## The idea in one minute

You want to know how a robot finds its way in a place it does not know. The thesis explains it, but reading a long document is hard work.

![You read a short topic, try it by moving the controls and answer hard questions.](docs/images/learn.en.svg)

1. **📖 Read.** Each topic starts with a summary. The detail opens if you ask.
2. **🕹️ Try.** Move the controls and see what changes.
3. **❓ Practice.** Answer the hard questions about the work.

The thesis was **defended and approved on 25 November 2026**. The site still shows the earlier notice, "in its defense process".

## Words you will find

| Word | What it means |
| --- | --- |
| Thesis | The written work that ends a university degree. |
| Interactive | A drawing that answers when you touch or move it. |
| Browser | The program you use to open web pages. |
| Terminal | The window where you give orders with text. |

## Quick start

To read the guide, just [open it](https://svn11x.github.io/tesis_explain/). To change it on your computer you need [Git](https://git-scm.com/downloads), [Node.js](https://nodejs.org/) 24 and [Python](https://www.python.org/downloads/) 3.11. Type this in a terminal:

```bash
git clone https://github.com/SVN11X/tesis_explain
cd tesis_explain
npm ci
npm run dev
```

Then open `http://localhost:4321/tesis_explain/` in the browser.

## One step further: what happens inside

![The pages and data are assembled, GitHub publishes them and your browser shows them.](docs/images/how-it-works.en.svg)

A program assembles the pages with their data and GitHub publishes the result. Almost everything runs in your browser. The exception is the artificial intelligence correction of the oral practice, which uses a separate service.

The figures about the robot come from the thesis. Each interactive says whether it shows measured data or sample data.

## Go deeper

| If you want to | Read |
| --- | --- |
| Read the whole document | [Thesis PDF, in Spanish](https://github.com/SVN11X/doc_tesis/blob/main/docs/submitted/thesis-corrected-v2.pdf) |
| Cite the work, build and test | [Reference](docs/reference.md) |
| Edit the guide | [Editing guide, in Spanish](docs/guia-de-edicion.md) |
| Understand the parts of the site | [How it works](docs/how-it-works.md) |
| See why it exists | [Goals](docs/goals.md) |

## Contributing

Report bugs or ideas with the GitHub issue forms. The rules for people and AI are in [AGENTS.md](AGENTS.md).

## License

Author: Sebastián Valderas Neculqueo, Universidad Tecnológica Metropolitana. The code uses the [MIT](LICENSE) license. The texts and own figures use [CC BY 4.0](LICENSE-contenido.md), which allows reusing them if you credit the author. The [icons](LICENSE-iconos.txt), fonts and third-party images have their own terms.
