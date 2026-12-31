# DESIGN.md — plugin-cmd: the command `cmd`

The umbrella `DESIGN.md` holds the laws and the rules general to every word. This file holds the design of
the command `cmd`, which this repository serves. Its rules have ids of their own, `D-CMDTOOL-<n>`.

**D-CMDTOOL-1 Tools inside a deployment are reached with `charly cmd <deployment> <command>`: the command
runs a single command in a running container, with inherited stdio, in the app container or in the one
`--sidecar` names; `-i` names the instance.** It is compiled-in: the exec dispatches the pod-lifecycle
`cmd` action over the reverse channel with inherited stdio, so the stream reaches the operator. `--notify`
(on unless `--no-notify`) sends a desktop notification on completion through the venue's session bus.

**D-CMDTOOL-2 There are no first-party per-application commands: an application's own commands stand under
its plugin's namespace.**

## Shapes

`candy/plugin-cmd/schema/cmd.cue` holds `#CmdPlugin`: the `command: "cmd"` contract and its configuration
surface.
