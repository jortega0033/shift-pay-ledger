# Releasing

The phase 1 engine release completes [the compiler and verification plan](PROJECT-PLAN.md). From a clean checkout run `python -m unittest discover -s tests`. Record the Python version, 40 hand-worked cases, 10,000 seeded comparisons, seeded fault outcomes and the revision checked. Run the planned local CLI on the worked agreement and compare its cents and explanation to the fixture.

Phase 2 adds the Chrome review and posted exports. Run that flow with external traffic unavailable and compare the export with the saved run after restart. The owner tags the checked revision.
