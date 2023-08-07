The TChecker VS Code extension requires access to TChecker tools `tck-syntax`, `tck-simulate`, `tck-reach` and `tck-liveness`. Please, make sure that the access path has been propertly set (see [Configuration of the extension](https://github.com/ticktac-project/tchecker-vscode/wiki/How-to-install-and-configure-TChecker-VS-Code-extension#configuration-of-the-extension)).

The extension recognizes files with extension `.tck` as TChecker files. In the sequel, we assume that one such file is opened in VS Code editor. Notice that tools are run on the current version of the file on the filesystem.

## Syntax checking

Syntax checking is launched from the Command Palette of VS Code, selecting `TChecker: Syntax check`. If the current file is syntactically correct, the message `Syntax OK` is displayed. Otherwise, an error message appears, and errors and warnings have been reported to the PROBLEMS panel of VS Code terminal.

## Simulation

Simulation is launched from the Command Palette, selecting `TChecker: tck-simulate`. The tool `tck-simulate` is launched on the current file. The command-line simulator is displayed in the OUTPUT panel of the VS Code terminal. An interaction window allows to answer the requests from the simulator.

## Verification

Verification tasks are setup as usual VS Code tasks in the file `.vscode/tasks.json` of the working directory. Observe that one should open directories containing TChecker file (as well as a `.vscode/tasks.json` file) instead of a TChecker file, in order to be able to use verification tasks.

If the current working directory does not contain any `.vscode/tasks.json` file, one can create a template file running `Tasks: Configure Task` from the Command Palette. Then choose, `Create tasks.json file from template`, and finally `Others`. This will results in a template with one simple task.

One can then add as many verification tasks as needed in the file `.vscode/tasks.json`.

