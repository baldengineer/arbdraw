Bridge 0.1.8 includes Tektronix AFG31252 adapter 0.1.1. The first transfer after a reboot now accepts the AFG's power-on event and checks for additional errors.

In Basic mode over LAN on firmware 1.6.5, the adapter verifies every sample through 16,000 points. For larger records it verifies instrument acknowledgement and channel settings, and the result states that individual samples were not read back. Two consecutive 131,072-point transfers passed on the bench. USB communication remains under investigation in the [USB issue](https://github.com/baldengineer/tek-afg31252-arbdraw-adapter/issues/3).

Download **`arbdraw-bridge-with-adapters-0.1.8.zip`**, extract it, and run
`python install.py` with Python 3.11 or newer. This installs the bridge plus the
OWON XDG3000 / Multicomp MP750290, Rigol DG1022, TekScope MSO2/MSO6, and Tektronix AFG31252
adapters in the same Python environment. On Windows, run
`arbdraw-bridge-tray.exe`; on macOS, run `arbdraw-bridge-menubar`; on other
platforms, run `python -m python_bridge`. Then open **File → Send to AWG** in
ArbDraw.

Use `python install.py --adapter owon-xdg3000`, `--adapter rigol-dg1022`, `--adapter tekscope`, or `--adapter tek-afg31252` if you need only one adapter package. The TekScope package registers both model-specific backends. Individual wheels and source distributions are also attached for manual installation and development. To add an adapter to an existing bridge installation, install its wheel with the same Python interpreter that installed `arbdraw-bridge.exe`.

An instrument connection also requires a suitable VISA implementation. See the [setup guide](https://github.com/baldengineer/arbdraw/blob/main/python_bridge/README.md) for details.
