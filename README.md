# UML Modeling Visualizer

![Live demo](https://img.shields.io/badge/live%20demo-GitHub%20Pages-4f46e5)
![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JavaScript-0ea5e9)
![Dependencies](https://img.shields.io/badge/dependencies-none-success)
![Diagrams](https://img.shields.io/badge/UML%20diagrams-6-orange)

An interactive, single-page visualizer for the six core UML diagrams taught in Software Engineering. Every diagram describes the **same running example, a text editor opening a file**, so you can see how one system looks from six different viewpoints. Click an element to read what it means, step through a sequence, or simulate a state machine.

**Live demo:** https://it24054-cyber.github.io/Software-Design-and-UML-Project/

---

## Highlights

- **Six diagram types in one page:** Use case, Class, Sequence, State, Activity and Package.
- **One consistent example** (Open file in a text editor) across all tabs, which makes the diagrams easy to compare.
- **Click to learn:** selecting any actor, class, message, state, action or package shows its role, flow or meaning in the side panel.
- **Interactive behaviour:** a step-by-step sequence player and a state machine you can drive with event buttons.
- **Export:** download the current diagram as **SVG** or **PNG**.
- **Light and dark theme** with a one-click toggle, and a responsive layout for desktop and phone.
- **No build step, no framework, no dependencies.** One HTML file with inline SVG.

---

## Topics covered

| Tab | What it shows | How to interact |
|---|---|---|
| **Use case** | Actor, five use cases, specialization (hollow arrow), `«include»` and `«extend»`, and a system boundary. | Click a use case to read its goal, preconditions, main flow and alternatives. |
| **Class** | `Editor`, `Document`, `Line`, the `FileStore` interface and its realizations `LocalFile` and `CloudFile`. Shows association with multiplicity, aggregation (hollow diamond), composition (filled diamond), realization and dependency. | Click a class or a relationship to see its role. |
| **Sequence** | Four lifelines, call and return messages, and an `alt [file exists] / [else]` fragment. | **Prev**, **Step**, **Play** and **Show all** replay the interaction message by message. |
| **State** | A document lifecycle: Closed, Opening, Open, Modified, Saving and Final, with initial and final pseudo-states and `event / action` labels. | Click an event button to fire a transition and watch the current state move. |
| **Activity** | Action nodes, a decision with guards, a merge, a **fork and join** for parallel actions, and two final nodes. | Click any node to read what it does. |
| **Package** | Four layered packages (`ui`, `domain`, `persistence`, `util`) and their dependencies. | Click a package to see what it contains and what it depends on. |

---

## UML notation used

| Notation | Meaning |
|---|---|
| Hollow triangle, solid line | Generalization (specialization) |
| Hollow triangle, dashed line | Realization (class implements interface) |
| Hollow diamond | Aggregation (weak whole-part) |
| Filled diamond | Composition (strong whole-part, parts die with the whole) |
| Dashed open arrow | Dependency, `«include»` or `«extend»` |
| Filled dot / bullseye | Initial node / final node |
| Diamond | Decision or merge |
| Thick bar | Fork or join (parallel flow) |
| `1`, `0..*`, `1..*` | Multiplicity on an association end |

---

## How to run locally

No build step or server is needed.

1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).

```bash
git clone https://github.com/it24054-cyber/Software-Design-and-UML-Project.git
cd Software-Design-and-UML-Project
# then open index.html in your browser
```

## Deploy with GitHub Pages

1. Push `index.html` to the `main` branch of a public repository.
2. Go to **Settings, Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
3. After a minute or two the site is live at `https://<username>.github.io/<repository>/`.

---

## Project structure

```text
Software-Design-and-UML-Project/
├── index.html   # the whole app: HTML, CSS and JavaScript in one file
└── README.md
```

## How it works

- **Data-driven diagrams.** Each diagram is built by a small function that places nodes and then connects them by name, so the layout lives in data rather than in hand-drawn paths.
- **A shared connector engine.** One `conn()` routine clips every line to the true border of its source and target (rectangles, ellipses and diamonds), adds the right UML marker, and supports curved transitions for the state diagram.
- **Inline SVG with theme variables.** Colours come from CSS variables, so the same drawing works in light and dark mode. Export resolves those variables so SVG and PNG files look identical to the screen.
- **A single selection model.** Clicking any element sets one selected key, which highlights the shape and loads its explanation into the side panel.

## Built with

- Plain HTML, CSS and JavaScript
- Inline SVG for all diagrams
- No external libraries

## Learning outcomes

After using this visualizer you should be able to:

1. Choose the right UML diagram for a given modelling question.
2. Read and draw use case, class, sequence, state, activity and package diagrams using correct notation.
3. Explain the difference between aggregation and composition, and between `«include»` and `«extend»`.
4. Trace one scenario through several diagrams of the same system.

## Reference

Lethbridge, T. C., & Laganière, R. *Object-Oriented Software Engineering: Practical Software Development using UML and Java* (2005), used as the basis for the notation and concepts.

## Author

**Mohammed Azraf Hossain Afsin**

ID: IT-24054

Department of Information and Communication Technology (ICT), Mawlana Bhashani Science and Technology University (MBSTU)
