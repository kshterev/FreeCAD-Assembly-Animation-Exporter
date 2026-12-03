# Validation suite (v1.2)

## Seven-component fixture

Follow [Fixture_instructions.txt](Fixture_instructions.txt) to generate a synthetic assembly in FreeCAD with `Create_Exporter_TestAssembly.FCMacro`. Use `Test_valid.json` for the expected successful path and `Test_collision.json` for the deliberately invalid path. Use 41 samples per stage. The expected results are documented in [geometry_validation.txt](geometry_validation.txt).

The fixture uses seven selected `Part::Feature` objects, not A2plus constraints. The intentional collision test was confirmed by the user in FreeCAD. The valid configuration was checked independently with OpenCASCADE; its native FreeCAD GUI export remains to be confirmed.

## Numerical collision regression tests

Run `CollisionTests_T10_T12.FCMacro` inside FreeCAD and select `AssemblyAnimationExporter.FCMacro` when prompted. Save the resulting report. Alternatively, with CadQuery installed, run from the repository root:

```sh
python tests/CollisionTests_T10_T12.FCMacro AssemblyAnimationExporter.FCMacro
```

The regression macro extracts the original collision-checking block and tests it with BREP geometry. It does not modify the exporter. [Recorded independent results](CollisionTests_T10_T12_results.txt) were obtained with CadQuery 2.8.0 and OCP 7.9.3.1 using an adapter, not native FreeCAD. The recorded timing values are illustrative, not a cross-platform benchmark.

- T10: face, edge and point contact, small gaps, sliding and rotated contact; all seven independent cases passed.
- T11: tiny overlaps and large-body corner overlaps; some intentionally overlapping cases are missed because of geometry-kernel tolerance or the configured volume cutoff.
- T12: a transient collision along a 10 mm translation; the collision is missed for some sampling grids (including the default 41 samples). The report records both detections and missed overlaps.

Failures in the numerical report are deliberately retained: they describe the limits of the current sampled algorithm and are not an assertion that the tool guarantees continuous collision-free paths. Test results are not a certification.

## Remaining validation

- Confirm the valid fixture, group motion, oblique displacement and JSON round trip in native FreeCAD.
- Test other real assemblies, repeated instances and high-resolution curved shapes.
- Confirm version 1.2 across browsers and OSs with offline local file opening.
- Measure export time, collision check time, HTML size and rendering performance at larger assembly sizes.
