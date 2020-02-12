The regression test policy for the medium-range weather app follows the general principles outlined in the [Regression Test Policy for UFS platforms and compilers](https://github.com/ufs-community/ufs/wiki/Regression-Test-Policy-for-UFS-Platforms-and-Compilers).

Currently, the policy has been implemented for a single component of the medium-range weather app, the UFS weather model. That policy can be seen [here](https://github.com/ufs-community/ufs-weather-model/wiki/Regression-Test-Policy-for-Weather-Model-Platforms-and-Compilers).

### Working document on platform and compiler support for the medium-range weather app public release in early 2020 (wishlist)

Note: "maintained by" in this context means that the code has been tested prior to the release and patches will be provided if needed in case of system upgrades.

**Specific platforms and compiler/software stacks**

Platform             | Compiler/software stack                      | Maintained by
---------------------|----------------------------------------------|--------------------------------
Apollo               | ???                                          | ???
Cheyenne             | GNU 8.3.0 with default software stack        | DTC
Cheyenne             | Intel 19.0.2.187 with default software stack | DTC
Endeavor             | Intel 19.the.latest with def. software stack | DTC
Gaea                 | Intel 18.0.3.222 with default software stack | DTC (to do: transition to GFDL)
Hera                 | Intel 18.0.5.274 with default software stack | EMC
Jet                  | Intel 18.0.5.274 with default software stack | DTC
Odin                 | ???                                          | ???
Orion                | ???                                          | ???
Stampede             | ???                                          | ???
Summit               | ???                                          | ???
SuperMUC             | ???                                          | DTC
WCOSS (which phase?) | Intel ??? with default software stack        | EMC

**Generic platforms and compilers**

Note: support for these platforms and compilers is limited to systems that were installed and configured following the installation instructions for the UFS public release (see INSERT-LINK-HERE)

Platform              | Compiler/software stack                          | Maintained by
----------------------|--------------------------------------------------|-------------------------
Amazon AWS Linux V??? | GNU ????? with default software stack (as AMI?)  | DTC ???
CentOS Linux VERSION? | GNU ????? with UFS public release software stack | DTC ???
Ubuntu Linux VERSION? | GNU ????? with UFS public release software stack | DTC ???
macOS Mojave 10.14.6  | GNU 9.2.0 with UFS public release software stack | DTC
