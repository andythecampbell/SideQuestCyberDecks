# 0002: Replicad/OpenCascade.js headless generator spike

Status: **Accepted**. Decision owner: Andy. Accepted after external STEP inspection and the bounded tessellation follow-up recorded on PR #12 and issue #13. Tracks issue #9. Evidence: [evidence/issue-9](../../evidence/issue-9/README.md).

## Decision

**Keep** Replicad/OpenCascade.js for headless B-rep and STEP generation in the next slice. The validated STEP is the authoritative interchange artifact. STL or 3MF is a derived fabrication artifact and is accepted according to topology, geometric fidelity and representative slicer behavior—not triangle regularity alone.

A bounded follow-up loaded the exact normalized STEP through native CadQuery/OCP 8.0.1.1 at the same 0.01 mm linear and 0.1 rad angular deflection. It reproduced the direct Replicad STL metrics exactly: 2,084 facets, 66.2836 mm maximum edge, 0.0408° minimum angle and 0.0684° first-percentile minimum angle. The mesh remained watertight, consistently oriented and one body of genus 4, with no degenerate or duplicate facets. This localizes the visually poor planar triangulation to the tested OpenCascade tessellation behavior rather than a defective B-rep or a Replicad-specific conversion. CadQuery is therefore not a reason to switch engines for this slice.

A deterministic 10 mm maximum-edge subdivision was also tested and rejected as a production step: it increased the mesh from 2,084 to 5,776 facets while preserving the inherited sliver angles. A maximum-edge limit is not a useful global gate for exact planar faces.

The spike answers one question: can one engine produce deterministic geometry files from explicit numeric inputs with recorded versions that pass the stated software checks? On the tested setup, yes. “Printable” here means exportable to formats consumed by the checked tools; it does not establish manufacturability.

- **Where generation runs:** headless Node, as the separately pinned `tools/generator-spike` package outside the app workspace. Browser or Worker execution was out of scope and is not assessed here.
- **Time box:** one focused implementation cycle, capped at one working day or one draft PR, as set by the foreman kickoff on issue #9.
- **Fixture:** one synthetic plate with a through-cut, pocket, three holes and rounded corners. Its values are invented and share no number with the catalog, snapshots or preview manifest. It proves the pipeline, not a Deck 001 part, and must never be printed as one.
- **Not a production endorsement.** Part-family choice, real inputs and the first installed part remain roadmap S5, after measurement.

## Must-haves

| Must-have | Result | Evidence |
| --- | --- | --- |
| Repeated runs give byte-identical primary output | **Pass.** Two clean processes match on STL, STEP and manifest. A kernel reused in one process also matches. A second Node release (24.22.2 vs 22.22.0) writes identical STL and STEP bytes, and the manifest differs only in the recorded runtime. | [12](../../evidence/issue-9/12-two-clean-runs.log), [15](../../evidence/issue-9/15-cross-runtime.log) |
| Export opens in an external tool with correct units | **Pass for the authoritative STEP.** Andy imported it into Onshape, confirmed that it is one usable solid with the expected dimensions and geometry, and accepted STEP as a viable ordering/manufacturing artifact. trimesh and ADMesh read the STL as one closed body at the requested size. A native OpenCascade build reads the STEP as one valid closed solid declaring millimetres. The STL's visible planar slivers are documented below and are not treated as a STEP failure. | [14](../../evidence/issue-9/14-external-validation.log), PR #12 |
| Packaging, install and runtime cost acceptable | **Pass for headless use.** Numbers below. | [11](../../evidence/issue-9/11-packaging.log), [16](../../evidence/issue-9/16-kernel-reuse.log) |
| Failures produce a useful diagnostic | **Pass in the tested contract.** Every failure exits non-zero with a stage and code. Validation and guard failures carry per-input issue paths; filesystem/internal failures carry stage-level structured issues where practical. Pre-publication failures write no artifact. Injected staging, write, rename and cleanup failures are covered, with original publication errors preserved. Kernel exceptions are decoded to their OpenCascade type and message. | [10](../../evidence/issue-9/10-kernel-diagnostic.red.log), tool suite |
| License compatible with the MIT app | **Pass for headless use.** Browser distribution has further obligations; see License. | [License](#license) |

## Acceptance results

Generated from `tools/generator-spike/fixtures/synthetic-plate.non-fabrication.request.json` at the recorded versions.

| Output | SHA-256 | Bytes |
| --- | --- | --- |
| `NON-FABRICATION-synthetic-plate-r1.stl` | `9cc920c3b06715e03bed96330d2a5f0cb38a2a012f44601a37b70e11cb44edfd` | 104284 |
| `NON-FABRICATION-synthetic-plate-r1.step` | `45d7e374f5caeaaa69a08aa484debccd7ed2b72ccd785bdd372a3b6a521a8552` | 73773 |

- **Dimensions:** 73.5 × 41.25 × 6.125 mm, equal to the explicit inputs (`max - min` per axis, exact in the B-rep, the STL and the re-imported STEP).
- **Solid count:** one. STEP carries one `MANIFOLD_SOLID_BREP`, one `CLOSED_SHELL` and no `OPEN_SHELL`. The STL is one closed, consistently oriented body of genus 4 (the through-cut and three holes), Euler characteristic −6.
- **Volume:** B-rep 17299.0599 mm³ against the analytic 17299.0599 mm³. Each operation's volume change is checked separately against its analytic value.
- **Units:** STEP declares `SI_UNIT(.MILLI.,.METRE.)`. Binary STL has no native unit field; interpreting its coordinates as millimetres is a manifest/project convention, and the file header records that convention.

The aggregate bounds, volume, topology and per-operation volume changes are regression checks. They do not independently prove every feature position.

The fabrication guard refuses, before the kernel loads and with no artifact written, any consumed physical fact not marked `datasheet` or `measured` with a durable source. Repository sources are checked beneath the canonical repository root; every component below it must be non-symlink and the final real path must remain contained. Durable means an existing non-empty `evidence/measurements/<subject>-<feature>-<YYYY-MM-DD>.md` record, or a datasheet title, locator and https URI or existing non-empty `evidence/datasheets/` file. Existence does not prove the citation supports the numeric value. Design parameters must record value, author, rationale and explicit test-evidence status. A synthetic value can never enter a fabrication request, and the only template is non-fabrication, so no path produces an artifact labelled for fabrication. A fully qualifying fabrication request clears every input check and is then refused only because no fabrication template exists, so the guard is not simply refusing everything.

## Normalized export settings

| Format | Settings | Normalization |
| --- | --- | --- |
| Binary STL | Linear deflection 0.01 mm, angular deflection 0.1 rad | The 80-byte header is replaced with a fixed non-fabrication header. Geometry bytes are unchanged. |
| STEP AP242 | `blobSTEP` with `write.step.schema=5`, millimetres | `FILE_NAME` timestamp fixed at `1970-01-01T00:00:00`. `PRODUCT` name replaced, because OpenCascade appends a process-wide counter to it. `FILE_DESCRIPTION` labelled non-fabrication. Geometry entities are unchanged. |

The STEP normalization is specific to the pinned exporter forms. It refuses any file where those forms are not found exactly as expected, so their timestamp or counter cannot survive silently; it is not a general STEP sanitizer. The `write.step.product.name` setting had no effect in this build, which is why the name is rewritten.

The manifest beside each artifact records structural generation inputs, generator, template, engine and runtime versions, the WASM hash, export settings, hashes, units, dimensions, solid count, per-stage volumes, kernel messages and diagnostics. Requests that successfully generate artifacts are non-fabrication requests containing synthetic inputs; their free-form notice is structurally omitted, so accepted generating requests cannot inject timestamps or local paths into the manifest. Timings appear only on the CLI's stdout.

Outputs are staged beside the destination and renamed into place. This contract requires an existing, trusted, stable output parent on one filesystem. It provides ordinary publication and normal failure cleanup, not race safety or crash durability.

## Packaging and runtime observed

Node 22.22.0, npm 10.9.4, Linux x86_64. See logs 11, 12 and 16.

- **Install:** 7 packages from `npm ci`. `node_modules` is 65.5 MB apparent, of which `replicad-opencascadejs` is 48.8 MB, including a 22.9 MB `replicad_single.wasm` (SHA-256 `a9335919…`).
- **Single run:** about 1.0 to 1.3 s inside the pipeline, including about 0.3 s kernel load. Peak RSS was about 560 to 640 MB across runs.
- **Exit latency:** the process stayed alive about 1.8 s after the pipeline returned, for roughly 3 s total wall time. Not investigated further, since it does not affect output.
- **Repeat use:** 25 runs in one process settled at about 120 ms each and about 520 MB RSS, with no growth beyond warm-up in that bounded sample. Kernel objects are not explicitly freed.

## License

Sources: installed packages and upstream repository files at the published commit `5e4ad9bb5a35bb9ae0571e91c25fa1897ba0570c` (the `gitHead` of both npm packages). Each installed `LICENSE` matches the upstream git blob.

| Package | Version | License | Primary source |
| --- | --- | --- | --- |
| `replicad` | 1.2.1 | MIT | [LICENSE](https://github.com/sgenoud/replicad/blob/5e4ad9bb5a35bb9ae0571e91c25fa1897ba0570c/LICENSE), blob `8c561c95c827aa10cae582785d6b7c632b36bc06` |
| `replicad-opencascadejs` | 1.2.1 | LGPL-2.1-only | [LICENSE](https://github.com/sgenoud/replicad/blob/5e4ad9bb5a35bb9ae0571e91c25fa1897ba0570c/packages/replicad-opencascadejs/LICENSE), blob `8000a6faacf471c537530805ab29523c7732e11a` |
| OpenCascade (in the WASM) | 8.0, as the build reports | LGPL-2.1 with the Open CASCADE exception | [LICENSE_LGPL_21.txt](https://github.com/Open-Cascade-SAS/OCCT/blob/master/LICENSE_LGPL_21.txt), [OCCT_LGPL_EXCEPTION.txt](https://github.com/Open-Cascade-SAS/OCCT/blob/master/OCCT_LGPL_EXCEPTION.txt) |

Other installed dependencies are permissive: `flatbush` 4.7.0 and `flatqueue` 3.1.0 (ISC), `opentype.js` 2.0.0, `@types/opentype.js` 1.3.10 and `zod` 4.6.5 (MIT).

Engineering assessment, not legal advice: the headless tool uses the LGPL build as a separately installed dependency and does not distribute it, so its use is compatible with the MIT app, and generated STL and STEP files are output rather than a copy of the library. **Shipping the WASM to users, for example in the browser, is distribution** and brings LGPL-2.1 obligations, such as the license text, notice and source availability, and allowing the library to be replaced. That is outside this spike and is a decision to make before any browser work.

## Limitations

- Determinism is proven on one Linux x86_64 host with two Node releases. macOS, Windows and ARM were not tested. Any engine version change is a new recording.
- The STEP was read back by another OpenCascade build, which is the same kernel family and not an independent parser. The STL's external checks are fully independent.
- The fixture covers one part. Other geometry can fail differently, particularly complex fillets, which preflight does not fully anticipate.
- Dimensions are exact, but the fillet leaves tangent vertices about 4×10⁻¹⁶ mm from zero. These are reported as they are, and log 06b retains the first run that exposed them. They are numeric noise, not an engineering tolerance.
- The binary STL analyzer rejects non-finite coordinates and repeated, collinear or near-zero-area triangles. It does not prove absence of self-intersections or complete vertex-manifold correctness.
- OpenCascade's tested STL tessellator can produce visually poor, high-aspect-ratio triangles on exact planar faces. Linear and angular deflection constrain surface approximation, not triangle shape; a large or thin coplanar triangle has zero deviation from its source plane. The native CadQuery/OCP control reproduced the same metrics. This remains a diagnostic warning, not a blocker for the accepted STEP path. Derived print meshes still require topology, deviation and representative slicer checks.
- Synthetic fixture separation is a regression check, not a security boundary.
- Nothing here validates printing, fit, tolerance, strength, material behaviour or manufacturability.
- License conclusions are engineering observations, not legal advice; obtain legal/advisory review before redistribution and preserve immutable OCCT/build provenance where available.

## Consequences

Roadmap S5 can build on this engine and manifest shape without a second engine. The next benchmark should generate a real mounting-plate/bezel coupon as validated STEP rather than spend more time regularizing the synthetic fixture's STL triangles.

The longer-term architecture remains a bounded centaur workflow: a person describes parts and design intent; an LLM produces a constrained, provenance-bearing specification and proposes placement; deterministic CAD code constructs the mounting plate and bezel; ordinary validators check geometry and fabrication constraints; and a person approves the result. The LLM must not emit unconstrained fabrication geometry or bypass measurement, clearance and provenance gates.

Before real fabrication, the guard still needs a fabrication-capable template and measured or datasheet-backed inputs. STL/3MF export and slicer validation remain downstream concerns and do not replace acceptance of the STEP/B-rep.
