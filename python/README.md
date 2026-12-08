# acom_music_box (Python)

[![CI Tests](https://github.com/NCAR/music-box/actions/workflows/CI_Tests.yml/badge.svg)](https://github.com/NCAR/music-box/actions/workflows/CI_Tests.yml)
[![codecov](https://codecov.io/github/NCAR/music-box/graph/badge.svg?token=OR7JEQJSRQ)](https://codecov.io/github/NCAR/music-box)
[![PyPI version](https://badge.fury.io/py/acom-music-box.svg)](https://pypi.org/project/acom-music-box)
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/NCAR/music-box/main?urlpath=lab%2Ftree%2Ftutorials)

Python implementation of the [MusicBox](https://github.com/NCAR/music-box) atmospheric chemistry box model, built on the [MUSICA](https://github.com/NCAR/musica) framework.

## Installation

```bash
pip install acom_music_box
```

### GPU Support

GPU-accelerated solving requires the NVIDIA PyPI index:

```bash
pip install --upgrade setuptools pip wheel
pip install nvidia-pyindex
pip install acom_music_box[gpu]
```

## Quick Start

### In-code mechanism

Define species, reactions, and initial conditions entirely in Python:

```python
from acom_music_box import MusicBox, Conditions
import musica.mechanism_configuration as mc

# Define species
A = mc.Species(name="A")
B = mc.Species(name="B")
C = mc.Species(name="C")

gas = mc.Phase(name="gas", species=[A, B, C])

# Define reactions
arr1 = mc.Arrhenius(name="A->B", A=4.0e-3, C=50, reactants=[A], products=[B], gas_phase=gas)
arr2 = mc.Arrhenius(name="B->C", A=1.2e-4, B=2.5, C=75, D=50, E=0.5, reactants=[B], products=[C], gas_phase=gas)

mechanism = mc.Mechanism(name="example", species=[A, B, C], phases=[gas], reactions=[arr1, arr2])

# Create and configure the box model
box = MusicBox()
box.load_mechanism(mechanism)

box.initial_conditions = Conditions(
    temperature=300.0,
    pressure=101000.0,
    species_concentrations={"A": 1.0, "B": 3.0, "C": 5.0},
)

# Optionally add evolving conditions at a specific time (seconds)
box.add_evolving_condition(300.0, Conditions(
    temperature=290.0,
    pressure=100200.0,
    species_concentrations={"A": 1.0, "B": 3.0, "C": 10.0},
))

box.box_model_options.simulation_length = 20   # seconds
box.box_model_options.chem_step_time = 1       # seconds
box.box_model_options.output_step_time = 4     # seconds

df = box.solve()
print(df)
```

### From a JSON configuration file

Load a music-box v1 JSON config from disk:

```python
from acom_music_box import MusicBox

box = MusicBox()
box.readConditionsFromJson("my_config.json")
df = box.solve()
print(df)
```

### Plotting results

```python
import matplotlib.pyplot as plt

df.plot(
    x='time.s',
    y=['CONC.A.mol m-3', 'CONC.B.mol m-3', 'CONC.C.mol m-3'],
    title='Concentration over time',
    ylabel='Concentration (mol m-3)',
    xlabel='Time (s)',
)
plt.show()
```

## Command Line Tool

MusicBox includes a `music_box` CLI for running configurations and built-in examples.

```bash
music_box -h
```

Run a built-in example (output printed to terminal as CSV):

```bash
music_box -e Chapman
```

Save output to a file:

```bash
music_box -e Chapman -o output.csv
music_box -e Chapman -o output.nc        # NetCDF format
music_box -e Analytical -o results.csv -o results.nc   # multiple outputs
```

Run your own configuration:

```bash
music_box -c my_config.json
```

### Plotting from the CLI

Plot species concentrations using matplotlib:

```bash
music_box -e Chapman -o output.csv --plot O1D
```

Plot multiple species groups:

```bash
music_box -e TS1 --plot O3 --plot PAN,HF
```

Change output units (default is `mol m-3`):

```bash
music_box -e TS1 --plot O3 --plot-output-unit ppb
```

## Tool: modelToMusicBox

This tool allows you to extract chemical species concentrations from WACCM or WRF-Chem model output and write them as MusicBox initial conditions.
Use the built-in help to display all options including template configurations and output files:

```bash
modelToMusicBox --help
```

You may specify a single point in space and date-time by passing single values to date, time, latitude, and longitude.
Altitude defaults to the surface.
You may also specify a rectangle or a cube by specifying pairs of values for latitude, longitude, and altitude.
ModelToMusicBox will average across a lat-lon bounding box when the latitude and/or longitude parameters
are specified as paired ranges: --latitude 40.0,49.0
Use a lat-lon variable (PBLH) to bound the vertical dimension at a specific height.
Run the following examples from the root level of your github repository, where you can see the sample_waccm_data/ sub-directory.

```bash
modelToMusicBox --waccmDir "./sample_waccm_data" --date "20260208" --time "06:00" --latitude 3.1 --longitude 101.7 --verbose
```

The command above should print two lines of Comma-Separated Values (CSV) to the console.
Since this command is run with --verbose, you will see diagnostic output as well.

```bash
modelToMusicBox --wrfchemDir "./sample_waccm_data/20250820/wrf" --date "20250820" --time "08:00" --latitude 47.0,49.0 --longitude "'-123.0,-121.0'"
```

modelToMusicBox uses a MUSICA configuration file to create a list of common chemical species between MusicBox and WACCM or WRF-Chem.
The default configuration file is in the ts1 example because that example has many species.
Use the --template parameter to specify your own configuration file (usually my_config.json).

```bash
modelToMusicBox --wrfchemDir ./sample_waccm_data/20250820/wrf --date 20250820 --time 8:00 --latitude 47.0,49.0 --longitude "'-123.0,-121.0'" --altitude surface,PBLH --template ./examples/ts1 --output conditions/initial_conditions-wrfchem.csv --verbose
```

If you request a pair of dates and a pair of times, modelToMusicBox will create evolving conditions over time rather than initial conditions.
You can expect to generate multiple rows of model output with time in the first column of the CSV file.
For multiple date-times there is no time interpolation between the two date-times that you specify for evolving conditions.
The script will simply extract variables at whatever model time steps are found between those two bounds.

```bash
modelToMusicBox --waccmDir ./sample_waccm_data --date 20260208,20260208 --time 00:00,23:00 --latitude "'-4.0,-2.0'" --longitude 101.0,103.0 --altitude 567.8,4567.8 --template ./examples/ts1 --output conditions/evolving_conditions-waccm.csv --verbose -v
```

When you specify waccmDir and wrfchemDir, modelToMusicBox will scan all the NetCDF files in that directory to determine the date-time steps that they contain.
Then when you specify a date-time for the extraction, modelToMusicBox will look for the time step within 5 minutes of the requested date-time.
If you specify a pair of date-times for evolving conditions, modelToMusicBox will use your date window and hour stride to locate the proper time steps.
You may specify several directories to scan; for example, WRF-Chem forecast output is often saved into daily directories:

```bash
modelToMusicBox --wrfchemDir ./sample_waccm_data/20250820/wrf --wrfchemDir ./sample_waccm_data/20250821/wrf --date 20250820,20250821 --time 08:00,08:00 --stride 24 --latitude 47.0,49.0 --longitude "'-123.0,-121.0'" --template ./examples/ts1 --output conditions/evolving_conditions-wrfchem.csv --verbose
```

modelToMusicBox will also follow links to NetCDF files, in case you need to avoid copying multi-GB files around.

### Altitude parameters

modelToMusicBox supplies three parameters related to altitude:
*  --altitude ALTITUDE   Height of extraction(s) above sea level (default), in meters.
*  -ba BASEALTITUDE, --baseAltitude BASEALTITUDE
*  -tf TOPOFILE, --topoFile TOPOFILE

#### -altitude
The altitude parameter controls the height(s) at which model results are extracted.
Note that since WRF-Chem and WACCM both implement a scheme of terrain-following coordinates,
the altitude does not strictly correspond to a fixed model level (by index).
Most model surfaces are wavy, meaning that they vary in altitude over the model domain.

The default altitude "surface" is the only altitude setting that selects a model level by index (the lowest).
Use PBLH or another variable name to specify altitude by some model-calculated value.
That variable should have dimensions of latitude and longitude, but not height/level.

For a single altitude parameter, modelToMusicBox will select the model level closest to that altitude,
but not below ground level.
For an altitude range, modelToMusicBox will select model levels such that alt1 <= level[n] <= alt2.

#### --baseAltitude
The base altitude can be specified as 'sea' or 'ground'.
If the user specifies ground, then modelToMusicBox will add the terrain height at each grid cell to the altitude parameter,
and use the sum(s) to select within the vertical column(s).

#### --topoFile
WRF-Chem model output routinely contains the variable HGT for terrain height;
WACCM output usually does not contain any variable for terrain height.
Specifying --baseAltitude ground requires modelToMusicBox to calculate the altitude above the terrain.
For WACCM output, the user has the option here to specify a separate topography file used in running WACCM.

```bash
--topoFile ~/WACCM/model-output/fv_0.9x1.25_nc3000_Nsw042_Nrs008_Co060_Fi001_ZR_sgh30_24km_GRNL_MERRA2_c171218.nc
```

You may obtain ACOM's topography file from WACCM downloads at: https://www.acom.ucar.edu/waccm/DATA/topography/

For WACCM, modelToMusicBox calculates the terrain height = PHIS / g,
where g = 9.80616 m/s2 is the gravitational constant used in WACCM.
If you leave out the --topoFile for WACCM while using baseAltitude ground,
then modelToMusicBox will approximate the terrain height with the lowest model level Z3.
Z3[surface] is a few meters above the actual terrain.

### End-to-end example
In this section we will fully import initial conditions from WRF-Chem and evolving conditions from WACCM.
We will run MusicBox after each step to ensure that the model conditions are indeed affecting the output.
Begin this exercise with an up-to-date github repository, and move to that root level directory.
We will copy sample configuration files into this root level; do not add them to the repository, but leave them Untracked in github.

```bash
cp examples/chapman/my_config.json .
```
```bash
cp examples/chapman/*.csv .
```

Produce MusicBox output from the standard example:

```bash
music_box --config my_config.json --output chapman-out-01.csv --verbose
```

You should now have a file of Comma-Separated-Values in your current directory: chapman-out-01.csv.
Since the WRF-Chem Lambert Conformal grid takes longer to extract, let’s use that model for initial conditions and WACCM later for evolving conditions.

```bash
modelToMusicBox --template . --wrfchemDir sample_waccm_data/20250820/wrf --date 20250820 --time 08:00 --latitude 40.0 --longitude -105.27 --output initial_concentrations.csv --verbose
```

Look for a revised file named initial_concentrations.csv in your current directory.
Run MusicBox with these new intial conditions derived from WRF-Chem model output.

```bash
music_box --config my_config.json --output chapman-out-02.csv --verbose
```

Use your favorite comparison tool (ls -l, diff, vim, spreadsheet, etc.) to confirm that the MusicBox output has indeed changed between Chapman output files 01 and 02.
Then create evolving conditions (with multiple time steps) from WACCM:

```bash
modelToMusicBox --template . --waccmDir sample_waccm_data --date 20260208,20260208 --time 00:00,23:00 --stride 6 --latitude 40.0 --longitude -105.27 --output conditions_Boulder.csv --verbose
```

Run MusicBox with the new evolving conditions:

```bash
music_box --config my_config.json --output chapman-out-03.csv --verbose
```

Finally, confirm that Chapman output file 03 is different from the first two output files.

## Tool: geckoAToMusicBox

This tool converts a [GECKO-A](https://geckoa.lisa.u-pec.fr/) mechanism directory into a complete, runnable MusicBox configuration (a single JSON file like `examples/analytical/my_config.json`). It reads the GECKO output files (`dictionary.out`, `reactions.dum`, `gasspe.dum`, `partspe.dum`, `pero*.dat`, `size.dum`), builds the mechanism with the MUSICA API, and writes the mechanism, box-model options, and initial conditions into one config.

Show all options:

```bash
geckoAToMusicBox --help
```

Basic usage — point it at a GECKO directory and an output path:

```bash
geckoAToMusicBox -i path/to/Hexane_2gen_GECKO -o my_config.json
```

To fill in photolysis rates, pass a GECKO `.phot` table and a solar zenith angle (in degrees).
This repository includes a sample photolysis file at `sample_photolysis/O3_300DU.phot`.
The tool linearly interpolates every photolysis channel in the table to that angle and bakes the rates into the configuration:

```bash
geckoAToMusicBox -i path/to/Hexane_2gen_GECKO -o my_config.json \
    --photolysis-table path/to/solarlight.phot --solar-zenith-angle 30
```

By default the generated box model runs for **1 hour with output every minute**, at 298.15 K and 101325 Pa, with every species initialized to 1 mol m⁻³. Override any of these:

```bash
geckoAToMusicBox -i path/to/Hexane_2gen_GECKO -o my_config.json \
    -p path/to/solarlight.phot -z 45 \
    --temperature 280 --pressure 90000 --initial-concentration 1.0 \
    --simulation-length-hours 2 --output-step-minutes 5 -v
```

Then run it like any other configuration:

```bash
music_box --config my_config.json --output gecko-out.csv --verbose
```

### Notes and current simplifications

Because the box-model solver is single-phase and one configuration represents one set of conditions, the conversion makes a few deliberate simplifications:

- **Single phase.** GECKO gas (`G…`) and aerosol (`A…`) species are placed in one gas phase; aerosol-origin species are tagged with `__gecko phase: aerosol`. The `AIN`/`AOU` gas–particle partitioning reactions become `USER_DEFINED` reactions (rate 0 unless you supply it), since there is no native partitioning operator.
- **RO2 pools** (`PERO1`–`PERO9`, `MEPERO`) become `USER_DEFINED` reactions carrying the GECKO Arrhenius parameters and pool id, because MICM has no built-in summed-RO2 operator.
- **Photolysis** is evaluated at the single chosen solar zenith angle and held constant for the run. Each photolysis reaction gets a unique name, and reactions that reuse a GECKO j-value all receive the same interpolated rate.
- **Initial concentrations** are a uniform placeholder (default 1 mol m⁻³ for every species); `M` and `O2` are excluded because they are derived from temperature/pressure.
- **Reaction rates** are translated exactly where MICM supports the form (Arrhenius with `D=1`, Troe/falloff, `TaylorSeries` for isomerization, and the EXTRA inorganic codes 100/500/501/502/550). Unsupported special forms are emitted as `USER_DEFINED` with their parameters preserved in `other_properties`.

The conversion is validated against the per-type reaction counts in `size.dum`.

## Development

Install as an editable package with dev dependencies:

```bash
pip install -e '.[dev]'
```

Run the test suite:

```bash
pytest
```

Run only unit or integration tests:

```bash
pytest python/tests/unit/
pytest python/tests/integration/
```
