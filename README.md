# 4-State Traffic Light Controller (Logisim Evolution)

Modular digital traffic light controller built from `FSM_Core`, `Phase_Timer`, `Output_Decoder`, and `CTR2`.

## Architecture
- **FSM_Core:** Two D flip-flops with hold/advance muxes cycling `00 -> 01 -> 10 -> 11 -> 00` when `ADVANCE` is high.
- **Phase_Timer:** Uses `Q1 XOR Q0` to select between `CNT == 3` (green phases) and `CNT == 2` (yellow phases).
- **Output_Decoder:** Combinational decode with `MR = Q1` and `SR = ~Q1` interlock.

## State Table
| State (Q1 Q0) | Q1 XOR Q0 | Active lights | ADVANCE condition |
| :--- | :---: | :--- | :--- |
| 00 | 0 | MG, SR | CNT == 3 |
| 01 | 1 | MY, SR | CNT == 2 |
| 10 | 1 | MR, SG | CNT == 2 |
| 11 | 0 | MR, SY | CNT == 3 |

## Notes & Known Caveats
- `CTR2` reset is currently tied to `RESET` rather than `ADVANCE`, so phase durations depend on counter alignment unless gated.
- On `main`, output pins are stacked `MR, MY, MG` (top) and `SR, SY, SG` (bottom).

## How to Run
1. Install Logisim Evolution.
2. Open `traffic_light.circ`.
3. Toggle `RESET`, enable clock ticks, and inspect `main` or the timing view.
