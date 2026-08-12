# CellModeller Tutorial 2

## Open the Colab notebook [here](https://colab.research.google.com/drive/1v3NV6Cz5RNTp0xLkVwg4ztZ84HLNHoOI#scrollTo=MonufBDOShn7).

### Expected Results
View the generated script [here](https://github.com/DRAGGON-Lab/SimBOL/blob/main/test/CM_BBa_02.py).  

Generated simulation:

![Simulation](https://github.com/DRAGGON-Lab/SimBOL/blob/main/images/BBa_02.png)

### Instructions
In the Colab notebook, press the start button on cell one to setup the environment.

Download the BBa_02.xml from [here](https://github.com/DRAGGON-Lab/SimBOL/blob/main/test/BBa_0002.xml) and upload it into the second cell. Then press the start button on cell three to convert it into a json.

Press the start button on cell four and edit the parameters to fine tune simulations. To recreate the example, leave values at defaults. Click the Save Parameters button and then the Generate CellModeller Script button. Copy the output.

Open WebCM and create a new simulation. Click the Edit Source button and paste the generated script. Click the Save Source button. Then, in the simulation window, click the Restart button to run the simulation. 

### Biophysics
This script simulates the repression of RFP by TetR, which is repressed by the small molecule aTc. The non-diffusible external chemical aTc is set at an initial concentration across the simulation which does not change. The value selected for this concentration must be reasonable to see the expected results, as otherwise either RFP or TetR will grow much too large without the necessary repression. Each cell's color is calculated using its concentration of RFP.


