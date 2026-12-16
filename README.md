# Jisung Yoo - Portfolio

Projects from my Electrical and Computer Engineering coursework at Oregon State University.

## Projects

### [Electric Moped LV Regulator](Electric_Moped_LV_Regulator) (KiCad)
Power and lighting board for a gas-to-electric moped conversion (senior design capstone). Steps a 76 V Li-ion pack down to 12 V and 5 V rails and switches the lights and horn. Designed, built and tested.
- Current-mode synchronous buck (UCC38C45, UCC27712, 150 V MOSFETs) with current-transformer sensing
- Start-up bias supply that hands off to a bootstrap from the 12 V rail
- 2 A 5 V buck for logic and display
- Six protected high-side output channels with a 555-based turn-signal flasher

### [Reliable Data Transmission](Network/Reliable_Data_Transmission) (Python)
A reliable data transfer (RDT) layer that sends a message correctly over a simulated unreliable channel that can drop, delay, reorder, and corrupt segments.
- Pipelined sending with sequence numbers and acknowledgments
- Timeout-based retransmission of lost segments
- Receive buffering that reassembles out-of-order data
- Flow control with a fixed receive window

**Files:** `rdt_layer.py` (protocol logic), `segment.py`, `unreliable.py` (channel simulator), `rdt_main.py` (driver)

```bash
cd Network/Reliable_Data_Transmission
python3 rdt_main.py
```

### [Small Shell](small%20shell) (C)
A Unix shell written in C with POSIX system calls.
- Built-in `cd`, `status`, and `exit` commands
- Runs other commands with `fork()` / `execvp()`
- Input/output redirection with `<` and `>`
- Background jobs with `&`, with completed jobs reported at the prompt
- `$$` expands to the shell's process ID
- Signal handling: Ctrl-C is ignored by the shell, and Ctrl-Z toggles foreground-only mode

```bash
cd "small shell"
gcc -std=gnu99 -o smallsh small_shell.c
./smallsh
```

## Skills
C, C++, Python, Verilog, AVR Assembly, Linux/POSIX, networking, KiCad, LTspice, FPGA, power electronics
