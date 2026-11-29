# Third-party components

DecocoSubs uses dynamically loaded libass and its dependencies from the official MSYS2 UCRT64 binary repository. These unmodified DLLs are separate from DecocoSubs and may be replaced with ABI-compatible builds. Their individual license texts are distributed alongside the renderer in `bin/licenses`.

`native-lock.json` records the exact packages, versions, SHA-256 hashes and download URLs used for this release. `tools/fetch_native.py` restores that locked dependency set and extracts the corresponding packaged license texts. MSYS2 package and source information: https://packages.msys2.org/ and https://github.com/msys2/MINGW-packages . The source package archives are available from https://repo.msys2.org/mingw/sources/ .

libass: https://github.com/libass/libass (ISC).
Other packages include FreeType, Fontconfig, FriBidi, HarfBuzz, libiconv, libunibreak, bzip2, Brotli, zlib, libpng, Expat, gettext, GCC runtimes, winpthreads, GLib, PCRE2, libffi and Graphite2. Their respective licenses govern the use and distribution of these third-party components. The installer includes their notices; no external process is embedded into Audition.

Adobe Audition is a trademark of Adobe. DecocoSubs is an independent project and does not bundle Adobe software.
