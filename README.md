The repository contains the python implementation of [SPIIRE](https://doi.org/10.5194/amt-19-7217-2026).

After publication, we realized that there is an inconsistency in the preprocessing used in the comparison between SPIIRE and IME in Section 3.2 Controlled Release Results of the above paper. Specifically, we used a [modified version](https://github.com/jfahlen/emit-ghg/tree/SPIIRE_paper_2026) of the matched filter relative to the [baseline version](https://github.com/emit-sds/emit-ghg). The modified MF uses a single iteration both to remove bias due to the presence of methane in the scene and to correct for nonlinearity in the matched filter's target absorption spectrum caused by scattering and the instrument spectral response function. The controlled release results for IME used the baseline processing (Figure 4) while those for SPIIRE used the modified processing (Figure 3). The EMIT comparisons in Figures 5 and 6 both used the baseline processing.

We include here updated results showing the performance of all four cases using the modified matched filter. While SPIIRE still generally outperforms IME for these cases, the improvement is less dramatic in comparison to IME when both use the same preprocessing.

<img src="AV3_IME_with_modified_MF.png" alt="AV3 IME modified MF" width="500">

<img src="AV3_SPIIRE_with_modified_MF.png" alt="AV3 SPIIRE modified MF" width="500">

<img src="EMIT_IME_SPIIRE_modified_MF.png" alt="EMIT AV3 SPIIRE modified MF" width="900">

