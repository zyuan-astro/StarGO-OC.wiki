1. The input file for this paper is created in `/NOTEBOOK/READ_ComaBer.ipynb`, saved in `/RES`. Run SOM:
```
cd SOM
python som_oc.py
```
The trained SOM will be saved as 4 files in `/RES`.

2. Map the mock data on the trained SOM:
```
python map_mock.py
```
This step is to estimate the contamination rate of the member list from the Milky Way field stars.

3. Group Identification on the trained SOM is implemented in `/NOTEBOOK/SOM_ComaBer_xyz_dn.ipynb`.
