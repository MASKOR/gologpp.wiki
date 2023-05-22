golog++ is a safe and accessible agent programming framework and language.

A golog++ program combines an action model with the ability to interleave planning and scripting.
It is comprised of a *Basic Action Theory* (BAT) and a (potentially [nondeterministic](Nondeterministic-Instructions)) imperative [program](Code-structure).
The BAT describes the world in terms of [fluents](Fluents), and how the agent can affect it in terms of [actions](Actions) and their effects. World state that is beyond the agent's control is described in terms of [Exogenous Actions](Exogenous Actions & Events) and [Exogenous Functions](Exogenous Functions & Sensing).
The program as a whole is declarative because the only side effects are the effects of actions on the world as described by the BAT.

In addition, golog++ is strictly typesafe.
[Type consistency](Types) is enforced throughout both the BAT and the imperative code.

The main program is conventionally a procedure called `main()`.

```C#
procedure main() {
    while (incoming_order())
        serve_coffee();
}
```

`serve_coffee()` could be another [procedure](Imperative-code) or an [action](Actions) call.


# Setup

## Basic installation

- Install _[ECLiPSe Prolog](http://eclipseclp.org/download.html)_
- Install _[ReadyLog](https://github.com/MASKOR/readylog) (e.g. to `~/readylog`)_
- Tell _golog++_ where to look for _ReadyLog_:
```bash
echo 'export READYLOG_PL=~/readylog/interpreter' >> ~/.bashrc
source ~/.bashrc
```
- In the _golog++_ root folder (e.g. `~/gologpp`): 
```bash
mkdir build && cd build && cmake ..
```
- Check the cmake output for errors, check in particular that _eclipse-clp_ and _ReadyLog_ have been found
- Compile (**CAUTION**: The parser build uses up to 2GB of RAM per object file, so on a 16-threaded system the parallel build may use up to 32 GB of RAM):
```bash
cmake --build .
# or in parallel:
make -j$(nproc) -l$(nproc)
```
- Run tests: `ctest`

## Installing platform modeling support
- Install _[libutap](https://github.com/MASKOR/libutap)_
- Install _[UPPAAL](https://www.it.uu.se/research/group/darts/uppaal/download.shtml)_ (e.g. to `~/uppaal64`)
- Tell _golog++_ where to look for the _verifyta_ binary: 
```bash
echo 'export VERIFYTA_DIR=~/uppaal64/bin-Linux' >> ~/.bashrc
source ~/.bashrc`
```
- Go to the _golog++_ build folder (e.g. `cd ~/gologpp/build`)
- Enable taptenc semantics: 
```bash
cmake -DBUILD_TAPTENC_SEMANTICS=ON ..
# or interactively:
ccmake ..
```
- Compile: 
```bash
cmake --build .
# or in parallel:
make -j$(nproc) -l$(nproc)
```
- Run tests: `ctest`
