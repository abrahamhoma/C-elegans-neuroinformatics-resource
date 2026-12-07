### Format
- This resource is formatted as a series of sheets each containing a 300x300 matrix.
- The columns and rows are an alphabetical list of the neurons in the hermaphrodite C. elegans worm (starting at ADAL, ending at VD9).
- CAN neurons (CANL, CANR) are not present in the data.
- For each connection of neurons, the column neuron is the presynaptic neuron and the row neuron is the postsynaptic neuron.
- For data relating to stimulation trials, the column neuron is the stimulated neuron and the row neuron is the responding neuron.

### Table of data

| Sheet | Sheet name            | Type of data                                                                              | Source of data                                                       | Null value represented as | Number of entries | Additional notes                                                                                                                                                 |
| ----- | --------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | WhiteWitvliet chem    | Chemical connection weight for L4 and adult hermaphrodite C. elegans                      | White et al 1986 / Witvliet et al 2021                               | 0                         | 4081              |                                                                                                                                                                  |
| 2     | WhiteWitvliet gap     | Electrical connection weight for L4 and adult hermaphrodite C. elegans                    | White et al 1986 / Witvliet et al 2021                               | 0                         | 1654              |                                                                                                                                                                  |
| 3     | Fenyves S1 polarity   | Polarity for chemical connections in C. elegans                                           | Table S1, from Fenyves et al 2020                                    | 'N'                       | 3638              | '+' : 1327, '-' : 245, 'complex' : 471, 'no pred' : 1415                                                                                                         |
| 4     | Fenyves S1 weight     | Chemical connection weight for hermaphrodite C. elegans                                   | Table S1, from Fenyves et al 2020; original source is wormwiring.org | 0                         | 3638              |                                                                                                                                                                  |
| 5     | Randi dfF (full body) | Change in fluorescence over initial fluorescence in neuron following stimulation (${\Delta}F/F_0$)          | Table F2 from Randi et al 2023 and correspondence with Dvali and Leifer         | 0                         | 24074             | Note that entry ('URYDL', 'ADER') (where ADER was stimulated and URYDL responds) has a ${\Delta}F/F_0$ = 0. This is the only neuron pair with ${\Delta}F/F_0$ = 0 and a non-zero q / OCC |
| 6     | Randi 1-q (full body) | 1-q, where q is false discovery rate of finding a functional connection between 2 neurons | -                                                                    | 0                         | 24075             | 1 - q > 0.95 means that a two neurons are functionally connected. There are 1310 neuron pairs with 1 - q > 0.95.                                                 |
| 7     | Randi OCC (full body) | Number of stimulation trials performed on a neuron pair                                   | -                                                                    | 0                         | 24075             |                                                                                                                                                                  |

### Acknowledgements
This project would not exist without the hard work of: 
- The authors of the White et al connectome: White, J.G., Southgate, E., Thomson, J.N. & Brenner, S.
- The authors of the Witvliet et al connectome: Witvliet, D., Mulcahy, B., Mitchell, J.K., Meirovitch, Y., Berger, D.R., Wu, Y., Liu, Y., Koh, W.X., Parvathala, R., Holmyard, D., Schalek, R.L., Shavit, N., Chisholm, A.D., Lichtman, J.W., Samuel, A.D.T. & Zhen, M.
- The authors of the signal propagation dataset: Randi, F., Sharma, A.K., Dvali, S. & Leifer, A.M.
- The authors of the synapse polarity dataset: Fenyves, B.G., Szilágyi, G.S., Vassy, Z., Sőti, C. & Csermely, P.

Special thanks to Sophie Dvali and Andrew Leifer for their correspondence and access to full-body C. elegans data.

White et al - https://doi.org/10.1098/rstb.1986.0056
Witvliet et al - https://doi.org/10.1038/s41586-021-03778-8
Fenyves et al - https://doi.org/10.1371/journal.pcbi.1007974
Randi et al - https://doi.org/10.1038/s41586-023-06683-4

