Welcome to the EPIPY wiki!

# Epipy is the python interface for EPISOL and relies on its kernel to perform 3DRISM calculations.

> [!WARNING]
> This is in its beta phase and the code will be continually improved 

> [!Tip] 
> Please highlight any issues you may experience!! 😄 

Epipy helps the user to setup and automatically modify input files then calls EPISOL to perform the calculation.
Epipy also includes some helpful functions for post-processing, including extratcing compressed 3DRISM output and loading into an array. Epipy also includes basic selection commands to select the desired regions of your 3DRISM grid, for example, select 4 $\mathring{A}$ around the individual resdiue names in a protein of interest.
```python
g_r = example.select_grid(f'guv around 4 resname {pick}')
```
<img width="650" height="250" alt="epipy_residue_list_g_r_around" src="https://github.com/user-attachments/assets/39421e2a-38eb-4a47-9362-1f04223327f3" />

Epipy also includes placement code that will place water oxygens on the highest $g(r)$ value and can be weighted based on any secondary input e.g. free energy

<img width="490" height="325" alt="epipy_placed_waters_6OUH" src="https://github.com/user-attachments/assets/23bbf62b-fb67-476d-a6c5-807631e33552" />

Epipy also includes some simple modification abilities, such as Laplacian and gaussian filters with easy selection commands for example:
```python
LoG_g_r = example.select_grid('laplacian of gaussian on guv with sigma 3.0') 
```
<img width="618" height="260" alt="methane_LoG" src="https://github.com/user-attachments/assets/57119349-8cd4-4de5-82b8-06de6f4a1c03" />





