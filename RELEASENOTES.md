### 0.29.1


* Dependency resolution is now skipped unless the link phase is active, so parallel multi-phase crafts no longer abort configure with `"MULLE__FOO__LIBRARY` was not found" when a dependency library does not exist yet
* Header-only (INTERFACE) libraries now clear `LIBRARY_COMPILE_TARGET` and `LIBRARY_LINK_TARGET,` preventing target personalization failures and values from a previous library leaking into the next one




* Darwin foundation is now documented as depending only on `MulleObjCBSDFoundation`
* Build environment registers `MulleObjCBundleFoundation` and drops the `libbacktrace` and `mulle-c11` overrides




* dylib detection in ``_resourcePath`` now tests the inherited ``_executablePathUTF8String`` instead of the removed ``_executablePath.object``
* ``_executablePath`` dylib fallback returns `bundlePath` via the accessor rather than the raw ``_path`` ivar

## 0.29.0

Various small improvements
