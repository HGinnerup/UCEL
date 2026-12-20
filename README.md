# UCEL – UPPAAL Component Extension Language

UCEL adds components and interfaces to the modelling language of [UPPAAL](https://uppaal.org), the model checker for networks of timed automata.
It comes as a plugin that runs inside UPPAAL's own editor and compiles UCEL to plain UPPAAL, so the model can be simulated and verified as usual.

UCEL was designed and built in 2022 by a group of six at Aalborg University as a university project.

## Why

A UPPAAL system is a flat list of processes wired together through global channels and variables.
Large models get hard to read and change: every channel is global, every process is listed by hand, and nothing groups the processes that belong together.

UCEL lets you describe the system the way you think about it:

- **Interfaces** bundle the channels and variables two parts of a model share, with `in` and `out` directions.
- **Components** group processes and sub-components behind a set of interfaces, and take parameters.
- **Build blocks** create processes and components with `for` loops and `if`, and connect them with `link`.

The compiler checks the model and flattens it into ordinary UPPAAL declarations, templates and a `system` line.
You keep using UPPAAL's editor, simulator and verifier as before.

## An example

This is the system declaration of [`examples/UCEL_broadcast.xml`](examples/UCEL_broadcast.xml): one broadcaster talks to five listeners, each over its own `Send` interface.

```c
// Global declarations
interface Send {
    chan com;
}

// System declarations
const int listener_count = 5;

comp Broadcaster(const int size) : (out Send com_lines[size]) {
    build : {
        Sender senders[size];
        for (i : int[0, size-1]) {
            senders[i] = Sender(com_lines[i]);
        }
    }
}

comp Listener() : (in Send com_line) {
    build : {
        Receiver receiver = Receiver(com_line);
    }
}

build : {
    Listener listeners[listener_count];
    Broadcaster broadcaster = Broadcaster(listener_count);

    for (i : int[0, listener_count-1]) {
        listeners[i] = Listener();
    }

    for (j : int[0, listener_count-1]) {
        link broadcaster.com_lines[j] listeners[j].com_line;
    }
}
```

`Sender` and `Receiver` are ordinary UPPAAL templates whose parameters are `out Send output` and `in Send input`.
The compiler turns this into plain UPPAAL (shortened):

```c
chan Send_0_com;
chan Send_1_com;
// ... one channel per link

broadcaster_senders_0_0 = Sender(Send_0_com);
broadcaster_senders_1_1 = Sender(Send_1_com);
// ...
listeners_0_receiver_5 = Receiver(Send_0_com);
listeners_1_receiver_6 = Receiver(Send_1_com);
// ...

system broadcaster_senders_0_0, broadcaster_senders_1_1, ..., listeners_4_receiver_9;
```

More examples are in [`examples`](examples): a buffer, a traffic light, a university with researchers and a coffee machine, and two benchmark models.

## How it works

```mermaid
flowchart LR
    A[UPPAAL editor<br/>document] --> B[Plugin reads<br/>the document]
    B --> C[Parser<br/>ANTLR 4]
    C --> D[Reference<br/>resolution]
    D --> E[Type<br/>checker]
    E --> F[Interpreter<br/>evaluates build blocks]
    F --> G[Code generator<br/>StringTemplate]
    G --> H[Plain UPPAAL<br/>model]
    H --> I[Back into the editor,<br/>or to the verifier]
```

The repository has three Gradle modules:

- [`compiler`](compiler): the UCEL compiler in Java.
  The grammar is [`UCEL.g4`](compiler/src/main/antlr/UCEL.g4), and each stage after parsing is an ANTLR visitor that adds to the parse tree: scopes and references, types, the values of constants and loops in build blocks, and finally the generated code.
- [`UppaalInterface`](UppaalInterface): a small model of a UPPAAL project (templates, locations, edges, queries) that the compiler works on, so the compiler does not depend on UPPAAL itself.
- [`Plugin`](Plugin): the UPPAAL plugin.
  UPPAAL is closed source, so the plugin is built only against the jars of an installed UPPAAL.
  It converts between UPPAAL's document and the project model, and adds a **UCEL** tab to the editor.

The **UCEL** tab has these controls:

- **Compile to Editor** replaces the document in the editor with the compiled UPPAAL model; **Undo** brings the UCEL version back.
- **Compile to Engine** sends the compiled model straight to UPPAAL's verification engine and leaves the UCEL source in the editor.
- **Try Build** only checks the model and lists errors and warnings.
- **Live Feedback** rechecks the model on every edit.
- **Benchmark** compiles the model repeatedly and times each compiler stage.

## Who did what

UCEL is a group project by [ChBLA](https://github.com/ChBLA), [HGinnerup](https://github.com/HGinnerup), [Nikolaibonderup](https://github.com/Nikolaibonderup), [SebastianLassen00](https://github.com/SebastianLassen00), [Simonbolsen](https://github.com/Simonbolsen) and [StevenDankMeister](https://github.com/StevenDankMeister).
The original repository is [ChBLA/DATP7](https://github.com/ChBLA/DATP7); this is a fork of it.

Henrik Ginnerup ([HGinnerup](https://github.com/HGinnerup)) made the UPPAAL plugin: getting a compiler into UPPAAL without access to UPPAAL's source code, and the Gradle build that installs the plugin and starts UPPAAL, so breakpoints in the compiler work while it runs inside UPPAAL.
He also took part in designing the language and writing the compiler.

## Getting started

### Requirements

- **Java 17.** The code uses Java 17 language features.
- **Gradle 7.x.** The build scripts use settings that Gradle 8 removed; Gradle 7.6 works.
- **UPPAAL 4.1.26-1 or later** from [uppaal.org](https://uppaal.org/downloads/), for the plugin.
  The compiler and its tests build without UPPAAL.

### Install the plugin

1. Clone the repository.
2. Set the environment variable `UPPAAL_HOME` to the root folder of your UPPAAL installation, so that `$UPPAAL_HOME/uppaal.jar` exists.
   The folder is usually named like `uppaal64-4.1.26-1`, and must be writable for the automatic install.
3. In the repository root, run one of:
   - `gradle runUppaal` to build and install the plugin, then start UPPAAL.
   - `gradle installPlugin` to build and install the plugin without starting UPPAAL.
   - `gradle buildPlugin` to only build `UCEL.jar` in the repository root.
     To install it by hand, create a `plugins` folder in the UPPAAL folder and copy `UCEL.jar` into it.
4. Start UPPAAL, open a file from [`examples`](examples), and open the **UCEL** tab.

Without `UPPAAL_HOME`, Gradle skips the plugin and prints a message saying so.
If the build cannot find UPPAAL's classes, `UPPAAL_HOME` points to the wrong folder.

### Run the tests

```sh
gradle :compiler:test :UppaalInterface:test
```

This needs neither UPPAAL nor `UPPAAL_HOME`.
The compiler has unit tests for every stage, from parsing to code generation.

In IntelliJ IDEA, set **Settings → Build, Execution, Deployment → Build Tools → Gradle → Run tests using** to **IntelliJ IDEA** for the tests to run from the IDE.

## Limits

- UCEL was a university project and is no longer developed.
- The plugin was built against UPPAAL 4.1.26 and has not been checked with later versions.
- The build needs Gradle 7.x and Java 17; it does not build with Gradle 8.

## Licence

GPL-3.0, see [LICENSE](LICENSE).
