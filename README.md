# Vitis HLS Matrix Multiplication

Lab 3 of my HW/SW Codesign course: a 5x5 matrix multiply (`int8 x int8 -> int16`) written in C++ and pushed through Vitis HLS, with a few rounds of optimization directives. The target part is `xc7z020clg484-1` with a 200 MHz clock (5 ns).

| Folder | What changes |
|---|---|
| `tut3A/` | Baseline project: source, testbench, C simulation |
| `tut3B/solution1_baseline` | No directives |
| `tut3B/solution2_pipeline_product` | `PIPELINE II=1` on the inner `Product` loop |
| `tut3B/solution3_pipeline_col` | `PIPELINE II=1` on the `Col` loop (the `Product` loop gets unrolled) |
| `tut3B/solution4_array_reshape` | Same as 3, plus `ARRAY_RESHAPE` on `a` (dim 2) and `b` (dim 1) so a whole row/column is read in one cycle |
| `tut3B/solution5_pipeline_function` | `PIPELINE II=1` on the whole function |
| `tut3C/` | Verification and IP export with the original tutorial sources |

Each folder stands on its own. To run one:

```
cd tut3B/solution4_array_reshape
vitis_hls -f run_hls.tcl
```

The script creates `matrix_mult_prj/` (git-ignored). The 3B scripts run C simulation, synthesis and C/RTL co-simulation, so you can compare latency and resources between solutions in the synthesis reports. The 3A and 3C scripts only run C simulation and leave the project for the GUI.

## License

MIT
