Welcome to the EPIPY wiki!

# Epipy is the python interface for EPISOL and relies on its kernel to perform 3DRISM calculations.

> [!WARNING]
> This is in its beta phase and the code will be continually improved 

> [!Tip] 
> Please highlight any issues you may experience!! 😄 

Epipy helps the user to setup and automatically modify input files then calls EPISOL to perform the calculation.
Epipy also includes some helpful functions for post-processing, including extratcing compressed 3DRISM output and loading into an array. Epipy also includes basic selection commands to select the desired regions of your 3DRISM grid, for example, select 4 $\mathring{A}$ around the individual resdiue names in a protein of interest.

<img width="850" height="301" alt="epipy_residue_list_g_r_around" src="https://github.com/user-attachments/assets/39421e2a-38eb-4a47-9362-1f04223327f3" />

Epipy also includes placement code that will place water oxygens on the highest $g(r)$ value and can be weighted based on any secondary input e.g. free energy
<img width="690" height="525" alt="epipy_placed_waters_6OUH" src="https://github.com/user-attachments/assets/23bbf62b-fb67-476d-a6c5-807631e33552" />





