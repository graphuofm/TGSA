# Security and provenance datasets

| Dataset | Content | Source |
|---|---|---|
| DARPA TC E3, CADETS | FreeBSD whole-system provenance | public Google Drive folder of the Transparent Computing program, Engagement 3 |
| DARPA TC E3, THEIA | Ubuntu whole-system provenance | same folder |
| LANL cyber1 | 58 days of authentication, process, flow and DNS events of an enterprise network, with red-team ground truth (`redteam.txt`) | `https://csr.lanl.gov/data/cyber1/` (public domain, behind a request form) |
| SNAP temporal graphs | social and citation interaction traces | `https://snap.stanford.edu/data/` |

## Conversion

```
tar -xzOf ta1-cadets-e3-official.json.tar.gz \
  | ./build/barry_tc_cdm_to_bin --out data/bin/tc-cadets-e3 --progress

./build/barry_lanl_to_bin --out data/bin/lanl-auth --auth auth.txt.gz --redteam redteam.txt.gz
```

`barry_tc_cdm_to_bin` turns CDM events into information-flow edges; the
direction policy (`kFlow[]` in `tools/tc_cdm_to_bin.cpp`) is documented per
event type. `barry_lanl_to_bin` maps computers to vertices and
authentications to edges and resolves the red-team file into the same
identifiers. Both converters document their options in the header of their
source file.
