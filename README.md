> **Download and extract first:** The complete 569-file dataset and analysis tree is distributed in [crl-rsu-selection_v1.0.0.zip](crl-rsu-selection_v1.0.0.zip). Extract it into an empty directory and run the commands below from that extracted directory. The archive includes SHA256SUMS for 568 files. Archive SHA-256: `502371e782ef570f80728dc5ddc033695a72c9b9f912f1d6b5c65acbb7b939d0`.

# RSU Selection for CRL Dissemination

Simulation data, analysis programs, and recovered simulation materials for:

**Selecting Roadside Units to Initiate Certificate Revocation List Dissemination in Vehicular Networks: A Simulation Study**

**Data contributor:** Liangjian Lei (雷良健), Nanchang Hangkong University (南昌航空大学).

The study compares entry layouts for one certificate revocation list release. The four main selection rules are Random, Random-Spaced, Spatial-Backbone, and Greedy-Cov2s. The archived records measure vehicle-side completion, completion delay, and rebroadcast counts under the saved dissemination settings.

## Study represented by this repository

The main payload dataset contains 480 runs: four payloads, four entry-selection rules, three LuST traffic snapshots, and ten communication seeds per combination. The main operating point uses ten active RSUs and a three-hop relay limit. The model represents a CRL as one application message and applies a verification delay. The separate fragmentation study belongs to a different experiment series.

| Setting | Main payload comparison |
| --- | --- |
| Traffic snapshot times | 4200, 5400, and 6600 s |
| Communication seeds | 0–9 in each snapshot |
| Candidate pool for Random, Random-Spaced and Spatial-Backbone | 324 sites |
| Greedy-Cov2s candidate collection | Separately assembled collection; see the selection provenance below |
| Active RSUs / relay hop limit | 10 / 3 |
| Payload sizes in bytes | 5120, 20480, 51200, 102400 |
| Payload labels in the manuscript | 5, 20, 50, 100 KB; each label uses 1024 bytes per KB |
| Release reference time after restoration | 5 s |
| Total RSU start-time span | 900 ms |
| Verification delay | 5 ms plus the recorded 2 ms jitter setting |
| Main completion deadline | 2 s after the release reference |

The 20 KB completion means reproduced from the main data are 84.68%, 95.04%, 96.45%, and 96.38%, in the method order above. The data also include the payload, budget/hop, and medium-density comparisons reported in the manuscript.

**Candidate-set provenance:** the three static-information rules use the recovered 324-point pool. Greedy-Cov2s was generated from a larger collection assembled from roadside and saved-position files. All thirty saved Greedy entries lie outside the 324-point pool at a 1 m tolerance. Thus the historical Greedy comparison varies both the available positions and vehicle-position information. The recorded candidate sources and coordinate checks are provided in `simulation/selection/README.md` and its accompanying CSV. The candidate sets and exploratory-experiment conditions should be described accordingly when interpreting these archived results.

## Contents

| Location | Contents |
| --- | --- |
| `data/payload/` | Corrected run-level payload data, field descriptions, source hashes, and reproduced tables |
| `analysis/payload/` | Programs for recomputing the payload comparison |
| `data/sensitivity/` | Budget/hop, medium-density, and exploratory supporting experiments, with their own settings |
| `analysis/sensitivity/` | Programs for recomputing the supporting comparisons |
| `simulation/` | Recovered historical source, configuration and placement materials, and provenance notes |
| `docs/` | Figure/table mapping and release verification notes |
| `SHA256SUMS` | Integrity checksums for the released files |

Start with the README in each data folder. The figure/table map identifies the dataset and calculation behind each numerical result, including the differing conditions of exploratory experiments.

## Recompute the results

The statistical reproduction uses the exported simulation records and Python 3. It does not require rerunning OMNeT++, Veins, or SUMO. Run the following from the repository root:

```bash
python3 analysis/payload/reproduce.py
python3 analysis/payload/verify_vehicle_metrics.py
python3 analysis/sensitivity/reproduce.py
```

Each program writes new summary files and records the checks it performs. The 83,200 archived vehicle records permit independent reconstruction of the 480 payload runs, followed by their group-level averages and intervals. Supporting experiments have separate run-level data and configuration descriptions. Some experiment tables reuse runs; do not add the row counts as independent experiments.

Optional plots use Matplotlib:

```bash
python3 -m pip install -r requirements-figures.txt
python3 analysis/plot_results.py
```

The resulting SVG plots visualize the released data; the figure/table map explains their correspondence to the manuscript.

Simulation materials document the historical model. The recovered source snapshot has its own date and provenance; exact historical build hashes were not saved for every run. See `simulation/README.md` before using the source to rerun simulations.

## External software and scenario

The manuscript reports OMNeT++ 5.6.2, Veins 5.2, and SUMO 1.10.0. Obtain these dependencies and the LuST scenario from their original projects:

- [OMNeT++](https://omnetpp.org/)
- [Veins](https://veins.car2x.org/)
- [SUMO](https://eclipse.dev/sumo/)
- [LuST scenario](https://github.com/lcodeca/LuSTScenario)

The preparation notes and included configuration files describe the experiment-specific inputs. Third-party software and scenario licenses remain with their respective projects.

## Citation and reuse

Use `CITATION.cff` to cite this data release and record the Git commit used in your analysis. The release is hosted on GitHub; it has no DOI. The named contributor and affiliation describe this repository's deposit, not an inferred complete manuscript author list.

Existing license notices are retained in included historical files. See `RIGHTS.md` for the status of original materials and third-party dependencies.
