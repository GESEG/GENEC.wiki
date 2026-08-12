This page is meant to complement, not replace the main [GENEC main manual](https://github.com/GESEG/GENEC/blob/release_202603/docs/GENEC.pdf).

After compiling genec and genec_makeini, you are ready to run your first model :)

An easy model to run is a (non-rotating: "S0") 15-solar-mass ("M015") model at solar metallicity (Z=0.014, "Z14"). You can use M015Z14S0 as the "starname" for this model.

We save models outside of the code directories so usually create a folder called something like "GENEC_models" wherever convenient and create a folder called "M015Z14S000" for your first model (under the GENEC_models general folder). We add more characters/digits compared to the starname as we might run the same mass/metallicity models with different input physics options.

`mkdir .../GENEC_models` 

[replace the three dots by your favourite path]

`cd !$`

`mkdir M015Z14S000`

`cd !$`

[these three lines go into your GENEC_models folder, creates the model folder and goes into it]




