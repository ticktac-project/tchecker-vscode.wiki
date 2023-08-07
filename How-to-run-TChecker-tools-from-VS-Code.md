The TChecker VS Code extension requires access to TChecker tools `tck-syntax`, `tck-simulate`, `tck-reach` and `tck-liveness`. Please, make sure that the access path has been propertly set (see [Configuration of the extension](https://github.com/ticktac-project/tchecker-vscode/wiki/How-to-install-and-configure-TChecker-VS-Code-extension#configuration-of-the-extension)).

The extension recognizes files with extension `.tck` as TChecker files. In the sequel, we assume that one such file is opened in VS Code editor. Notice that tools are run on the current version of the file on the filesystem.

## Syntax checking

Syntax checking is launched from the Command Palette of VS Code, selecting `TChecker: Syntax check`. If the current file is syntactically correct, the message `Syntax OK` is displayed. Otherwise, an error message appears, and errors and warnings have been reported to the PROBLEMS panel of VS Code terminal.

## Simulation

Simulation is launched from the Command Palette, selecting `TChecker: tck-simulate`. The tool `tck-simulate` is launched on the current file. The command-line simulator is displayed in the OUTPUT panel of the VS Code terminal. An interaction window allows to answer the requests from the simulator.

## Verification

Verification tasks are setup as usual VS Code tasks in the file `.vscode/tasks.json` of the working directory. Observe that one should open directories containing TChecker file (as well as a `.vscode/tasks.json` file) instead of a TChecker file, in order to be able to use verification tasks.

If the current working directory does not contain any `.vscode/tasks.json` file, one can create a template file running `Tasks: Configure Task` from the Command Palette. Then choose, `Create tasks.json file from template`, and finally `Others`. This will results in a template with one simple task.

The file below shows an example with two tasks. The first one "green reachability" uses algorithm covreach of `tck-reach` to check reachability of a state with label "green" in the current file (whose name is specified by the variable `${file}). The second one "green liveness" checks repeated reachability of a state with label "green" using algorithm ndfs of `tck-liveness`. One can then add as many verification tasks as needed in the file `.vscode/tasks.json`, with various verification goals or algorithms/options of TChecker tools. Please, run `tck-reach -h` and `tck-liveness -h` to get a list of available command-line option for both tools.

Configured tasks are run from the Command Palette using `Tasks: Run Task`. The result of the task is output in the TERMINAL panel of VS Code terminal.

Notice that in the example below, we provide the full path to `tck-reach` and `tck-liveness`. This is not needed if the path to these binaries in your PATH environment variable (a future release will use the path provided in the configuration of the extension).

```json
{
    // See https://go.microsoft.com/fwlink/?LinkId=733558
    // for the documentation about the tasks.json format
    "version": "2.0.0",
    "tasks": [
        {
            "label": "green reachability",
            "type": "shell",
            "command": "/full/path/to/tck-reach -a covreach -l green ${file}",
            "presentation": {
                "reveal": "always",
                "panel": "new"
            }
        },
        {
            "label": "green liveness",
            "type": "shell",
            "command": "/full/path/to/tck-liveness -a ndfs -l green ${file}",
            "presentation": {
                "reveal": "always",
                "panel": "new"
            }
        }
    ]
}
```