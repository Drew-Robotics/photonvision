# MSVC 19.52 Translation3d shim

MSVC 19.52 (VS 18.12) x64 `/O2` miscompiles wpimath's inline
`Translation3d::operator+`: Z gets Y's value. In photonlib that made the Windows
Release tests fail (`VisionSystemSimTest` lost a target, `ConstrainedPnpOneTag`
was ~6 cm off) while Debug passed. WPILib fixed it in
[allwpilib#9732](https://github.com/wpilibsuite/allwpilib/pull/9732), which is
not in 2027.0.0-alpha-8.

`shared/config.gradle` puts this directory ahead of wpimath's headers for MSVC
builds. `Translation3d.hpp` is alpha-8's header with #9732 applied, nothing else.

Delete this directory and its `/I` in `shared/config.gradle` once
`wpilibVersion` includes #9732.
