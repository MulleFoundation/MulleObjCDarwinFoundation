### 0.29.1


* Darwin foundation is now documented as depending only on `MulleObjCBSDFoundation`
* Build environment registers `MulleObjCBundleFoundation` and drops the `libbacktrace` and `mulle-c11` overrides




* dylib detection in ``_resourcePath`` now tests the inherited ``_executablePathUTF8String`` instead of the removed ``_executablePath.object``
* ``_executablePath`` dylib fallback returns `bundlePath` via the accessor rather than the raw ``_path`` ivar

## 0.29.0

Various small improvements
