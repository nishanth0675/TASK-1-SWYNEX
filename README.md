# Task 01: Specify logic (simulated digital controller)

All data is synthetic practice data.

## Specification
`y(next) = (NOT reset) AND enable AND input_a AND input_b`

| reset | enable | input_a | input_b | y after next rising edge |
|:-:|:-:|:-:|:-:|:-:|
| 1 | X | X | X | 0 |
| 0 | 1 | 1 | 1 | 1 |
| 0 | any other combination of enable, input_a, input_b | | | 0 |

X = don't care. All 16 rows: `output/truth-table.csv`.

## Clock and reset assumptions
The supplied files define no clock or reset behaviour, so these are my decisions:

1. One clock; `y` updates on its rising edge.
2. Reset is synchronous and active-high, and overrides all other inputs.
3. `enable = 0` drives `y` to 0 (it does not hold the old value), matching `expected_output` in the data.
4. Inputs are synchronous to the clock and meet setup and hold times.
5. `y` is unknown until the first rising edge.
6. Inputs must be 0 or 1. Missing values are rejected, never filled in.

## Workflow (original to output)
1. `input/`: unchanged copies of the three supplied CSVs.
2. `src/run.py`: checks the data, then simulates `src/controller.v` with `src/tb.v`.
3. `output/`: truth table and validation results.
4. `evidence/`: run log, simulation log and negative-control log.

No supplied values were changed. `observed_output` and `result` columns were added to the truth table.

## Run it
Needs Python 3 and Icarus Verilog (tested with 12.0). From this folder:

    python3 src/run.py

## Validation
- T01: all 16 supplied rows match the simulated output.
- T02: a synthetic row with a blank `input_b` is rejected.
- T03: a synthetic row with `input_a = 2` is rejected.
- Timing: a synthetic sequence confirms that reset takes effect only on a clock edge.
- Negative control: one expected value is deliberately made wrong, and the testbench reports the failure.

## Limitations
- RTL simulation only: no synthesis, static timing analysis or hardware test.
- Missing and invalid values are caught by the Python input check, not by the hardware.
- Metastability and asynchronous inputs are not handled.
- The clock period in the testbench (10 ns) is arbitrary and is not a timing claim.
