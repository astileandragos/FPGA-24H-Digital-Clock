# FPGA 24-Hour Digital Clock

A complete 24-hour digital clock hardware implementation on the Digilent Nexys 4 FPGA board. The project features real-time tracking, a state-machine-based time-setting interface, and dynamic display multiplexing.

## Hardware Demo
*Live demonstration of the digital clock running on the Nexys 4 board, showing the time-setting functionality and blinking effects.*  
![Clock Demo](video_24hclock.gif)

## Tech Stack
- **Language:** VHDL
- **Hardware:** Digilent Nexys 4 (Artix-7)
- **Tools:** Xilinx Vivado

## Controls
| Button | Function |
|---|---|
| `BTNC` | Enter time-setting mode, or return to normal mode |
| `BTNL` / `BTNR` | Move between the Hours, Minutes and Seconds fields |
| `BTNU` / `BTND` | Increase or decrease the selected field. On Seconds, either button resets the seconds to `00` and rounds the minutes up from :30. |
| `CPU RESET` | Reset the clock to `00:00:00` |

## Key Features
- **24-hour timekeeping:** BCD counters for seconds, minutes and hours that roll over from `23:59:59` to `00:00:00`.
- **Time-setting FSM:** A four-state machine (`NORMAL`, `SET_HOURS`, `SET_MINUTES`, `SET_SECONDS`). The field being edited blinks at 5 Hz.
- **Clock enables instead of derived clocks:** 1 Hz (timekeeping), 1 kHz (display refresh) and 5 Hz (blinking) enables, all generated from the 100 MHz system clock.
- **Debounced buttons with auto-repeat:** Each button produces one clean pulse per press, followed by a 250 ms lockout. Holding a button repeats the pulse 4 times per second, so values can be scrolled quickly.
- **7-segment multiplexing:** A 1 kHz enable scans the digits one at a time, fast enough that the display appears steady. A leading zero in the hours is blanked.

## Hardware Architecture
The system is highly modular, separating the clock dividers, the main counter logic, and the 7-segment display drivers.

### RTL Schematic
Block diagram showing the interconnection between the debouncers, clock dividers, main counter, and decoder modules:  
![RTL Schematic](rtl_schematic_24h_clock.png)

### FSM State Diagram
The Finite State Machine controlling the time-setting interface (Hours, Minutes, Seconds) triggered by the hardware buttons:  
![FSM Diagram](state_diagram_24h_digital_clock.png)

### Project Structure
| File | Description |
|---|---|
| `main_file.vhdl` | Top-level entity (`counter`) connecting all modules |
| `clock_counter.vhd` | Time-setting FSM and the BCD time counters |
| `clk_1hz.vhd`, `clk_1khz.vhd`, `clk_5hz.vhd` | Clock-enable generators for timekeeping, display refresh and blinking |
| `debouncer.vhd` | Button debouncer with auto-repeat (`ClockButton`) |
| `decoder.vhd` | 7-segment multiplexing, BCD-to-segment decoding and field blinking |
| `nexys4_clock_constraints.xdc` | Pin and clock constraints for the Nexys 4 |

## Simulation & Verification
The design behavior was functionally verified using Vivado Simulator with custom testbenches.

**1. Display Multiplexing**  
Verified the 1kHz refresh rate, ensuring proper anode scanning (`11111110`, `11111101`, etc.) and BCD-to-7-segment conversion.  
![Multiplexing Waveform](multiplexare_tb.png)

**2. FSM Transitions**  
Validated the state machine transitions (e.g., `NORMAL` to `SET_HOURS` upon pressing the center button) and the hardware debouncing logic:  
![FSM Waveform](switch_states_tb.png)

## How to Run
1. Open a new RTL project in Xilinx Vivado.
2. Import all the `.vhd`/`.vhdl` source files and the `nexys4_clock_constraints.xdc` constraint file.
3. Set `main_file.vhdl` (entity `counter`) as the Top Module.
4. Run Synthesis, Implementation, and Generate Bitstream.
5. Program the FPGA board.

## AI Usage
Artificial Intelligence tools were utilized during the development of this project to enhance workflow efficiency:
- **Testbench Generation:** Assisted in writing boilerplate code and structuring timing events for the VHDL simulations.
- **Debugging:** Used to identify syntax errors, troubleshoot FSM logic transitions, and resolve debouncer timing issues.
- **Documentation:** Helped format and structure the project documentation for better readability and presentation.
