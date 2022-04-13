
1. Make sure [the PMI](https://projects.eclipse.org/projects/modeling.gmf-runtime/) has an appropriate release record for the version, with the correct date and high level description of the changes in the version.
2. Create and publish the release tag.
   For historical reasons dating back to CVS, the format for tag names is `RX_Y_Z` (e.g. `R1_13_0`).
   ```sh
   git tag R1_14_2
   git push origin R1_14_2 
   ```
3. Launch [the main build job](https://ci.eclipse.org/gmf-runtime/job/gmf-runtime-master/) with the `BUILD_TYPE` parameter set to `R`.
   This will publish the p2 repo inside <https://download.eclipse.org/modeling/gmp/gmf-runtime/updates/releases/>.
   Note that the folder name is based on the build timestamp, and not on the version number itself.
4. If the release will be contributed to the Eclipse Simultaneous Release, update the `gmp-gmf-runtime.aggrcon` file to reference the new location and feature version.
