# How frontends work <!-- omit in toc -->

An explanation of frontends.

---

Frontends follow a very simple architecture as illustrated in the diagram below.
- [Frontend definition](#frontend-definition)
- [Frontend implementations](#frontend-implementations)
  - ["Direct API" implementation](#direct-api-implementation)
  - ["Proxy" implementation](#proxy-implementation)
  - [Frontends and expansion modules](#frontends-and-expansion-modules)

### Frontend definition

A frontend is the part of goputer that a user interacts with when running their code. It shows and outputs from their code (video/I**O**/sound) and takes in any inputs (mouse/keyboard/**I**O). The frontend does this by interfacing with the runtime. 

The frontend doesn't handle any rendering as such, this is instead handled by the runtime in software and the framebuffer is passed to the frontend.

### Frontend implementations

![Frontend architecture](assets/frontend_structure.png)

#### Diagram explanation <!-- omit in toc -->

The core runtime (the part which runs the compiled `.gpasm` files) for goputer is contained within the shared library/WASM file. This shared library will also contain the API layer/proxy used to communicate with the frontend language.

#### "Direct API" implementation

When the frontend is also written in Go an API implementation is used. This means that the runtime is used as a library when the frontend is written, negating the need for a second shared library file. Instead everything can be integrated into the same executable. An example frontend following this implemenation structure can be found in the [`frontends/gp32`](https://github.com/sccreeper/goputer/tree/main/frontends/gp32) folder in the goputer repository.

#### "Proxy" implementation

A proxy implementation is required when the frontend is not written in Go, but is instead written in another high level language like JavaScript or Python.

In this case a shared library is written in Go, exposing the required methods/data from the goputer Go library to the frontend language.

For languages with the capability to load C shared libraries a shared library (`.so/.dll`) file is used. You can see an example of this in the [`goputerpy`](https://github.com/sccreeper/goputer/tree/main/frontends/goputerpy) frontend.

For languages like JavaScript, where there is no C library loading (a requirement for this frontend was to run in a web browser) a library compiled to the WebAssembly format is used. An example of this implementation is can be found in the [`frontends/web`](https://github.com/sccreeper/goputer/tree/main/frontends/web) directory.

#### Frontends and expansion modules

Frontends can choose to have custom expansion module implementations or used the existing implementation provided by the `pkg/expansions` package. It is recommended to have at least a system module with feature parity with the default system module implemented. A good example of a frontend which has it's own expansion module implementation is the web frontend.
