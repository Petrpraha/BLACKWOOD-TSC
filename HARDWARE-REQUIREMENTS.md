# Hardware and software requirements

| Component | Requirements and evidence |
|---|---|
| Host | Linux and a current browser for the documented environment. A standard x86-64 workstation can run the Python portal. |
| Python | Python 3, FastAPI, Uvicorn and module dependencies including NumPy. Plotting and signal analysis use additional numerical packages. |
| Files and diagnostic tools | Module-specific programs are optional. Examples include MuPDF utilities for vector extraction, Ghidra for decompilation and forensic image readers for storage workflows. |
| Local AI | A compatible llama.cpp backend and separately licensed GGUF weights. A small model is suitable for the documented CPU scenario. There is no measured project-wide minimum RAM figure. |
| Hardware access | USB, radio and storage workflows depend on devices and permissions. Synthetic and offline file workflows do not require attached peripherals. |

The documented platform is a lab workbench. There is no supported CNC-controller or RF transmit requirement.
