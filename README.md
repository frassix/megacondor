# megacondor

Parallel [cosima](https://github.com/zoglauer/megalib) simulations on HTCondor, set up from one small card.

```bash
./megacondor new flat my_photons          # 1. creates sims/my_photons.ini
nano sims/my_photons.ini                  # 2. edit it
./megacondor submit sims/my_photons.ini   # 3. builds the jobs and submits them
./megacondor status my_photons            # 4. follow it
```

Use `prepare` instead of `submit` to build everything and look at it first.

Just the steps, with example cards: [HOWTO.md](HOWTO.md).

## The three modes

| `mode`   | Spectrum                                   | Energy range                                  | Typical use                 |
|----------|--------------------------------------------|-----------------------------------------------|-----------------------------|
| `flat`   | flat (or `logflat`)                        | `emin`..`emax`                                | response, effective area    |
| `flux`   | realistic, from `fluxes/*.dat`             | `emin`..`emax` (empty = whole file)           | background, real rates      |
| `cutoff` | flat (or `logflat`)                        | where the particles of `fluxes/*.dat` are (`emin`/`emax` can narrow it) | background, flat in energy |

`./megacondor info` shows the energy range and flux of every particle (`--theta "0 90"` for a window).

**The cutoff range.** The charged-particle files (electron, positron, muons, proton, he4) have a non-zero but
tiny flux over the whole grid, 11 keV to 897 GeV. So `cutoff` uses the energies that hold all the particles
except the fraction `flux_tail` (default 0.001 = 0.1%) at the low end and at the high end, computed with the
real spectrum in your theta/phi window. For theta 0..60 this gives e.g. electrons 12 keV-3.2 GeV,
muons 28 MeV-120 GeV, protons 4 MeV-455 GeV. `flux_tail = 0` uses the whole grid.

## The card

One `[simulation]` section. Templates with comments are in `templates/`.

| Key                 | Meaning                                                                | Default         |
|---------------------|------------------------------------------------------------------------|-----------------|
| `name`              | run name; output goes to `<output_root>/<name>/`                       | required        |
| `mode`              | `flat`, `flux` or `cutoff`                                             | required        |
| `particles`         | one or more: `photon pho511 electron positron proton neutron he4 muplus muminus` | required |
| `triggers`          | triggers to simulate, summed over all jobs (`1e6` is fine)             | required        |
| `jobs`              | parallel jobs                                                          | 1               |
| `emin`, `emax`      | energy range in keV                                                    | flat: required  |
| `theta`             | `0` = on-axis, one value = point source, `min max` = range (deg)       | `0`             |
| `phi`               | one value with a single theta, `min max` with a theta range            | `0` / `0 360`   |
| `spectrum`          | `flat` or `logflat` (equal counts per decade), flat and cutoff modes   | `flat`          |
| `binning`           | `none`, `linear` or `log`: one energy bin per job (flat and cutoff modes) | `none`       |
| `bin_width`         | linear bins of this width in keV, one job per bin (replaces `jobs`)    |                 |
| `output_root`       | the .sim.gz files go to `<output_root>/<name>/`                        | site.ini        |
| `log_dir`           | put the run's condor log in `<log_dir>/<name>.condor.log` (relative = inside the repo) | in the run files |
| `flux_tail`         | cutoff: fraction of the particles left out at each end of the range    | `0.001`         |
| `file_prefix`       | prefix of the output files: `Wizard_` gives `Wizard_proton_0001...`     |                 |
| `mc_info`           | `init-only` (initial particle + interactions summary) or `all` (full MC truth, much bigger files) | `init-only` |
| `first_interaction` | photons only: `any`, `photo`, `compton`, `pair`, `rayleigh` (forced, see below) | `any` |
| `combine`           | `yes`: all particles in one simulation, at their real relative rates   | flux: `yes`, else `no` |
| `geometry`          | another `.geo.setup`                                                   | ComPair (site.ini) |
| `seed`              | first seed (each job gets `seed + n`)                                  | random          |

**Several particles.** With `combine = no` every particle gets its own `jobs` jobs and `triggers` triggers.
With `combine = yes` there is one set of jobs simulating the mix; in flux mode the mix has the real
relative rates from the `.dat` files.

**Energy bins.** With `binning = linear` (or `log`) the energy range is split into `jobs` contiguous bins
and each job simulates one bin, with `triggers / jobs` triggers. Example: `emin = 100`, `emax = 1000`,
`jobs = 50` gives 100-118, 118-136, ..., 982-1000 keV. `bins.txt` in the run files maps each job
(and so each output file) to its bin. With `binning = log` the bins have equal width in log(E).
With `bin_width = 1000` you get 1 MeV bins with edges on whole MeV and one job per bin.
A run may not have more than 10000 jobs (see `sims/hadrons.ini` for a worked example).

**Direction.** theta is the angle the particle comes *from*, measured from the instrument axis (cosima far field).
In flux mode the `.dat` table is cut to the theta/phi window, so the angular distribution stays realistic.
A single direction uses the spectrum of the `.dat` file in that direction.

## Always the same (not configurable)

* **1 CPU, 2 GB memory, 200 MB disk per job.** The cluster kills jobs that ask for more.
* **Monte Carlo information**: `StoreSimulationInfo init-only` by default; `mc_info = all` in the card stores everything (with ionization).
* **Triggers only**: every run stops after a number of triggers, and only triggered events are stored.
* **A different seed for every job.** cosima's default seed is the clock, so jobs that start in the same second would produce identical events.

These are set in `lib/megacondor/build.py` under `FIXED SETTINGS`.

## Site settings: `config/site.ini`

Paths that may change: the MEGAlib setup script, `HOME` for the jobs, the default geometry, the output root
and the work root (both on a disk the workers can see), the flux files, and the keyword for `first_interaction`.

## Forced first interaction

`first_interaction` needs the patched MEGAlib (`frassix/set_first_interaction`, see its `CosimaUpdates.md`).
It adds to the photon source the line `Photon.ForceFirstInteraction <COMP|PHOT|PAIR|RAYL>`.

* Only the **first interaction of the primary photon** is forced, at a physically correct position. Everything
  after it is analog: the scattered photon, the electrons, the secondaries interact normally, so a `compton`
  file still contains PHOT, BREM, ... lines. Check the first `IA` after `IA INIT`, or the `CC ForcedFirstInteraction`
  line of each event.
* No event is discarded. Every event has `CC ForcedFirstInteraction <id> <type> <OK|FAILED> <weight>`, where the weight
  is the probability that this photon's first interaction would have been of that type. With far-field sources
  (different paths for every photon) the events must be weighted. `FAILED` (weight 0) means the forced process was
  impossible on the whole path, e.g. PAIR below 1.022 MeV.

## What a run looks like

The output directory holds only the simulations; everything else is kept apart, under `work_root`
(`config/site.ini`, by default `/data2/SIU/sim/.megacondor`):

```
<output_root>/<name>/       <job>.inc1.id1.sim.gz   (nothing else)

<work_root>/<name>/
├── card.ini          the card used (for the record)
├── summary.txt       what was generated
├── jobs.submit       HTCondor submit file
├── jobs.list         job name, source file, seed
├── output_dir        where the .sim.gz files go
├── inputs/           flux tables / spectra cut to your window (flux mode)
├── sources/          one .source per job, plus .progress / .done / .failed markers
├── incomplete/       partial outputs of resubmitted jobs
└── condor.log        the one HTCondor log of the run (or <log_dir>/<name>.condor.log)
```

There are no per-job log files. A job that fails writes the reason, the host and the last
40 lines of cosima's output into `sources/<job>.failed`; a job that succeeds leaves only `<job>.done`.

A run is never overwritten: change `name` for a new run. Runs prepared before `work_root` existed
(everything in `<output_root>/<name>/`, outputs in `sim/`) keep working with `status` and `resubmit`.

## Commands

| Command                              | What it does                                                    |
|--------------------------------------|-----------------------------------------------------------------|
| `new <flat\|flux\|cutoff> <name>`    | copy a template to `sims/<name>.ini`                            |
| `info [--theta ..] [--phi ..]`       | particles, energy ranges and fluxes of the `.dat` files         |
| `prepare <card>`                     | build the run directory, do not submit                          |
| `submit <card \| run>`               | prepare (if needed) and `condor_submit`                         |
| `status <run> [--all]`               | triggers done (total and per particle), jobs done / running / idle / held / failed / stopped, and a table of the running jobs (`--all`: every unfinished job) |
| `resubmit <run>`                     | rerun failed and stopped (removed, killed) jobs with new seeds; jobs still in the queue are left alone |

`<run>` is a run name, a run directory or its card. To follow a run live:
`watch -n 60 ./megacondor status <run>`.

## When things go wrong

| Symptom                                   | Look at / do                                                         |
|-------------------------------------------|----------------------------------------------------------------------|
| jobs stay idle                            | `condor_q -better-analyze <cluster>`                                 |
| `status` shows failed jobs                | the reason is printed; cosima's last lines are in `<work_root>/<name>/sources/<job>.failed` |
| `status` shows stopped jobs               | removed or killed by the cluster (often memory): `./megacondor resubmit <run>` |
| `status` shows held jobs                  | `condor_q -hold` says why; `condor_rm` them, then resubmit           |
| `cosima not found`                        | `[megalib] setup` in `config/site.ini`                               |
| ROOT complains about `HOME`               | `[megalib] home` in `config/site.ini`                                |

## Repository

```
megacondor          the command
config/site.ini     cluster paths
templates/          one commented card per mode
sims/               your cards
fluxes/             ComPair2 background flux tables (cosima 3D format)
lib/                python code + run_cosima.sh (runs one job on a worker)
tests/              python3 -m unittest discover -s tests
legacy/             the old scripts, for reference
```
