# Full-Stack Web Development

A structured learning archive of lecture exercises and small projects covering frontend development, JavaScript and introductory server-side development.

## Learning path

| Module | Topics | Selected examples |
| --- | --- | --- |
| [HTML & CSS](Html-css%201-11%20lectures) | Semantic markup, layouts, styling, animations and SCSS | [Cooking landing page](Html-css%201-11%20lectures/10th%20lecture/cooking/index.html), [Hotel landing page](Html-css%201-11%20lectures/10th%20lecture/landing%20page%20Luxe/index.html) |
| [Bootstrap](Bootstrap) | Responsive grids and UI components | [Lecture 15 homework](Bootstrap/15th%20lecture/homework%202/index.html) |
| [JavaScript](Javascript) | Language fundamentals, DOM, events, asynchronous programming | [DOM exercise](Javascript/28th%20lecture/exercise/index.html), [Async JavaScript](Javascript/36th%20lecture%20async%20Js/app.js) |
| [Node.js](Node.js) | Modules, system information, Express and templating | [Express server](Node.js/40th%20lecture/server.js), [Routes and EJS](Node.js/40th%20lecture/routes/server.js) |

## Getting started

```sh
git clone https://github.com/MRamiko/Full-Stack-Web-Development.git
cd Full-Stack-Web-Development
```

Most HTML exercises can be opened directly in a browser. For examples using fetch or local JSON, serve the repository over HTTP:

```sh
python -m http.server 8000
```

For Node.js exercises, install the root dependencies:

```sh
npm ci
node "Node.js/40th lecture/server.js"
```

Open http://localhost:3000. For the separate EJS routing exercise, install the missing optional template engine locally first:

```sh
npm install --no-save --package-lock=false ejs
node "Node.js/40th lecture/routes/server.js"
```

Open http://localhost:3500/user/1/example. Stop servers with Ctrl+C.

## Repository notes

- Exercises retain their original lecture grouping to show learning progression.
- Some early examples are incomplete or experimental; this is not a single deployable full-stack application.
- The root package lock records the dependencies for the Node.js examples.
- The original final project is maintained separately in [Ravensbrew](https://github.com/MRamiko/Ravensbrew). The historical `project` submodule can be initialized with `git submodule update --init --recursive` if needed.
- See [COURSEWORK.md](COURSEWORK.md) for a suggested review sequence.

## Author

Amiran Oniani · [GitHub](https://github.com/MRamiko) · [LinkedIn](https://www.linkedin.com/in/amiran-oniani/)
