This page is meant to complement, not replace the main [GENEC main manual](https://github.com/GESEG/GENEC/blob/release_202603/docs/GENEC.pdf).

After compiling genec and genec_makeini, you are ready to run your first model :)

An easy model to run is a (non-rotating: "S0") 15-solar-mass ("M015") model at solar metallicity (Z=0.014, "Z14"). You can use M015Z14S0 as the "starname" for this model.

We save models outside of the code directories so usually create a folder called something like "GENEC_models" wherever convenient and create a folder called "M015Z14S000" for your first model (under the GENEC_models general folder). We add more characters/digits compared to the starname as we might run the same mass/metallicity models with different input physics options. For this example, use M015Z14S000 as the directory name and M015Z14S0 as the starname entered when creating and launching the model. [gs]

```bash
mkdir -p "$HOME/GENEC_models/M015Z14S000"
cd "$HOME/GENEC_models/M015Z14S000"
```

These commands create the model directory inside `GENEC_models` in your home directory, then move into it. [gs]

Once in the model folder, you can create the initial input files using the genec_makeini script:

`/path/to/GENEC/bin/genec_makeini` [gs]

[Replace "/path/to/GENEC" with the actual path to the GENEC code]

You are asked a few questions by this script. Enter `M015Z14S0` for the star name, `15 0.014` on one line for the mass and metallicity, and `0` for the rotation velocity. At the initial menu of optional parameters, select `0` to keep the defaults for this short test. [gs]

The variable `nzmod` controls the number of stellar models computed in each batch and defaults to `1000`. For this first test, set it to `10`. The launcher can run multiple batches, so this setting alone does not stop the calculation after ten models. [gs]

To change it during initialisation, select `1` (CHARACTERISTICS inputs) in the parameter-card menu, then `1` (`nzmod`), and enter `10`. Enter `0` to leave that submenu, then `0` again to generate the initial input file. Alternatively, change `nzmod=1000` to `nzmod=10` in `ini_M015Z14S0.com` before launching. [gs]

The variable `iauto` is set to `1`. It is easier if you change it to `2`.

Change its value in the `&VariousSettings` section of `ini_M015Z14S0.com` before launching. [gs]

To reach core collapse, best to change settings for the nuclear reaction network and the equation of state: `3: Chemical network` and select `1: 23 network` . Then select `0` to move to the next step and select `2: PHYSICS inputs` and then `3: ieos` and finally `1 = Timmes`.

You can also select different options when creating the initial files (check the manual for more details).

Before launching, add or update the following definitions in `~/.bashrc`, replacing `/path/to/GENEC` with the actual location of your GENEC repository: [gs]

```bash
export GENEC_INPUT_DIR="/path/to/GENEC/src/"
export GENEC_DEFAULT_PROGRAM="/path/to/GENEC/bin/genec"
export GENEC_EMAIL_ADDRESS=""
```

These specify the input-data directory and compiled executable. The email address is left empty for this local test. After saving the file, run `source ~/.bashrc` to apply the settings to your current terminal session. [gs]

You are now ready to start your first GENEC model. To do this, type:

`python3 /path/to/GENEC/tools/GENEC_launch.py -N -m 10 M015Z14S0` [gs]

The `-N` option disables email notifications. The `-m 10` option requests a stop at model 10; use it alongside `nzmod=10` for this short test. [gs]

Your terminal windows should then be filled with output as the computation proceeds. This test should finish automatically. To interrupt a run manually, type Ctrl-C. [gs]

For a successful ten-model test, look for convergence messages such as `Modele converge`, followed by: [gs]

```text
STOP Sequence successfully computed !
Model 10 reached.
```

Here, `STOP Sequence successfully computed` indicates that the batch finished successfully, and `Model 10 reached.` confirms that the launcher reached the requested stopping point. [gs]

An IEEE floating-point notice alone does not necessarily mean the calculation crashed. Check the convergence messages, stopping point and generated output files, and retain any warnings when reporting a problem. [gs]

You can now go back to the manual and the [main Wiki page](https://github.com/GESEG/GENEC/wiki).