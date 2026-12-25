# RKR Medical — Formal Lean 4 Invariants for NMR Structure Elucidation (v1.0.0)

**Author:** RKR Networks LLP (RKR Medical, Part of RKR Networks)  
**Version:** 1.0.0  
**Scope:** 12 machine-checked Lean 4 algebraic invariants for Nuclear Magnetic Resonance (NMR) structure elucidation (`0 Mathlib`, `0 sorry`, `0 native_decide`, `0` custom axioms; 4 theorems depend on no axioms at all).

## Machine-Checked Theorems (`NMRInvariants.lean`)

1. `ihd_saturated_alkane_zero` — Exact integer `2 * IHD = 0` for saturated alkanes.
2. `ihd_ring_or_pi_increment` — Each ring or pi-bond increments `2 * IHD` by `+2`.
3. `zeeman_T_shift_field_invariance` — Larmor frequency shift ratio invariance across magnetic field strengths.
4. `mcs_signal_dilution_bound` — Maximum Common Substructure (MCS) signal-dilution inequality (`k <= n -> k * eDiag <= n * eDiag`).
5. `enantiomer_achiral_zero_T` — Enantiomer chemical-shift indistinguishability in achiral isotropic media.
6. `labile_exchange_conservation` — Stoichiometric proton integral and labile H/D exchange conservation bound.
7. `joint_shift_multiplicity_dominance` — Strict dominance under positive-weight joint chemical-shift and multiplicity scoring.
8. `bounded_cap_outlier_bound` — Upper bound for capped bipartite spectral alignment errors.
9. `pi_charge_neutrality` — Pi-electron charge neutrality conservation.
10. `nuclear_spin_trace_zero` — Zero-trace conservation for combined Zeeman and J-coupling spin Hamiltonians.
11. `nyquist_fid_aliasing_free` — Time-domain FID Nyquist aliasing-free sampling bound.
12. `bloch_mcconnell_coalescence_mono` — Monotonicity of the two-site Bloch-McConnell coalescence threshold in frequency separation.

## Verify Locally (Lean 4.33.1)

```bash
lean NMRInvariants.lean
sha256sum -c SHA256SUMS.txt
```

Compiles cleanly in under 1 second (`exit 0`) with Lean 4.33.1 and no external libraries.

## License & Notice

- **License:** MIT License (`LICENSE`).
- Open for independent verification—reach out to `aj@rkr-networks.com` if you'd like to collaborate.
- Independent work by RKR Networks LLP; not affiliated with or endorsed by Google Research.
