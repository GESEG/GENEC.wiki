If you restart the model from the same point/series, (change the necessary parameters in the input file using your favourite file editor, then) simply restart using the launch python script, e.g.:

`python3 ../../GENEC/tools/GENEC_launch.py -i M015Z14S0.input M015Z14S0`

If you need/want to restart from another point/series, first use the MakeInput script:

`python3 ../../GENEC/tools/MakeInput.py M015Z14S0 4001`

This copies the s file for time step 4001 output into a revised *input file (and uses the content of the corresponding b file to restart the model). You can then edit the input file to make the changes you want and then restart the model with the launch command above.

