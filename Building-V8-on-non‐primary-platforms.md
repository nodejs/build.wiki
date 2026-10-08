These are my notes from building V8 outside Node.js specifically on RISC-V. I'll note that I have also done it on ppc64le on UBI (RHEL) and some of the steps on there were a little easier than on this setup, but this should be generic enough to work on most systems.

Prerequisites:
- clang 21 (may work with later)
- python less than 3.14

Because of the above I decided that Ubuntu 25.10 was the best option as it had most of the correct versions of the various prereqs available.

Note that you can also build python 3.13 fairly easily if required - this will require the openssl dev headers (`libssl-dev` on Debian systems):
```
wget https://www.python.org/ftp/python/3.13.15/Python-3.13.15.tar.xz
tar xpfJ Python-3.13.15.tar.xz 
cd Python-3.13.15/
./configure --prefix=/usr/local/python3.13
make -j8
make install # as root
```

# First - some setup and building clang21:

```
apt install build-essential ccache git curl cmake python3
git clone https://github.com/llvm/llvm-project.git
cd llvm-project
git checkout release/21.x
mkdir build
cd build
cmake -DLLVM_ENABLE_PROJECTS=clang -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local/clang-21 -G "Unix Makefiles" ../llvm
cmake --build . -j12
cmake --build . --target install
```
References:
- https://llvm.org/docs/CMake.html#id4
- https://llvm.org/docs/GettingStarted.html#requirements

# Build ninja and gn

Note that ninja is required to build gn so you can't build both in parallel. I put these bits that I build myself into $HOME/bin and included that into the path in this example:

```
# setuptools provides distutils, lld avoids clang++: error: invalid linker name in argument '-fuse-ld=lld'
apt install lld lsb-release pkg-config python3-httplib2 python3-setuptools
git clone https://github.com/ninja-build/ninja.git
git clone https://gn.googlesource.com/gn
mkdir ~/bin
cd ninja && git checkout release && ./configure.py --bootstrap && cp -p ninja ~/bin && cd ..
cd gn && python3 build/gen.py && ninja -C out && cp -p out/gn ~/bin && cd ..
fetch v8
```
This should give you most of the prereqs that you need

# Clone Google's depot_tools

```
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
```
Note that if you're not on x64 various things in there won't work, so we have to use the versions of `ninja` and `gn` we have on the system in preference to the ones in depot_tools. This contrasts with most of the V8 docs. Set your environment as follows (Python only needed it you self-compiled earlier to get a version pre-3.14):
```
export PATH=/usr/local/python3.13/bin:/usr/local/clang-21/bin:$HOME/bin:$PATH:$PWD/depot_tools
export VPYTHON_BYPASS="manually managed python not supported by chrome operations"
export RUSTC_BOOTSTRAP=1
export DEPOT_TOOLS_BOOTSTRAP_PYTHON3=0
```
The last of these is required when depot_tools is not at the start of your path.

When you do this you'll get a `third_party/llvm-build/Release+Asserts/bin` folder which contains various binary tools (compiler and associated things) for x64 which will not work for your setup. In order to replace these with useful ones you should delete (or move) these and link to the ones you want to use. There may be another way of overriding this, but this method should work:

```
mkdir v8/third_party/llvm-build/Release+Asserts/bin/backup
mv v8/third_party/llvm-build/Release+Asserts/bin/* v8/third_party/llvm-build/Release+Asserts/bin/backup
ln -s /usr/local/clang-21/bin/* v8/third_party/llvm-build/Release+Asserts/bin
ln -sf /usr/bin/ccache v8/third_party/llvm-build/Release+Asserts/bin/clang
ln -sf /usr/bin/ccache v8/third_party/llvm-build/Release+Asserts/bin/clang++
```
Without this the compiler won't run, and other methods of fixing this up may result in issues such as:

```
../../third_party/libc++/src/include/stddef.h:39:15: fatal error: 'stddef.h' file not found
   39 | #include_next <stddef.h>
      |               ^~~~~~~~~~
1 error generated.
```

# Fetch V8

The depot_tools provides helper utilities for cloning V8 and its subtrees. This is via the `fetch` command and the underlying `gclient` command. Note that once you've done a fetch various things are put in place (`.gcs_entries` `.gclient` and the `v8` directory) which prevent you from running an initial fetch again so if you run into a problem and cannot run `gclient sync` which typically brings things up to date then you'll need to delete those three entries from the file system.

```
fetch V8
cd v8
./build/install-build-deps.sh
git checkout 14.6.202
```
Note that this can take a while. The last line is optional but may be useful if you're trying to work with a version that corresponds to a specific version of Node.js (Check which V8 version is in a particular Node.js version by looking at https://nodejs.org/dist/index.json)

# Build V8

The recommended way in the V8 docs is to use `tools/dev/gm.py x64.release` and `tools/dev/gm.py x64.release.check` to run the tests but that probably wont' work for our less common architectures so you can use:

```
gn gen out/riscv64.release --args='is_debug=false target_cpu="riscv64" v8_target_cpu="riscv64" v8_enable_temporal_support=false clang_use_chrome_plugins=false'
tools/dev/v8gen.py list # Optional step which will show the available targets
taskset -c 0-7 nice ninja -C out/riscv64.release
```
`taskset -c 0-7 nice` optional but I wanted to restrict it on my laptop and when running on a K3 where it needs to be limited to one set of cores and not detect all 16!

You can show the list of `--args` parameters usein `gn args --list out/riscv64.release` to see which ones are available e.g. `v8_use_external_startup_data=false`

Note that you may run into issues with compiler warnings being treated as errors. The easiest way to deal with them is to just eliminate some of those flags e.g.

```
find build/ \( -name "*.gn" -o -name "*.gni" \) | \
  xargs sed -i -e '/-fdiagnostics-show-inlining-chain/d' \
               -e '/-fno-lifetime-dse/d'\
               -e '/-fsanitize-ignore-for-ubsan-feature=array-bounds/d' \
               -e '/-fsanitize-ignore-for-ubsan-feature=return/d' \
                -e '/-Wno-unsafe-buffer-usage-in-static-sized-array/d' \
                -e '/-Wno-unused-but-set-global/d' \
                -e '/-fno-lifetime-dse/d' \
                -e '/-fsanitize-ignore-for-ubsan-feature/d' \
                -e '/-fdiagnostics-show-inlining-chain/d'
```
The final four slightly indented ones were what I used for ppc64le, the first few I added for RISC-V.

# Run the tests

```
python3 tools/run-tests.py -j 12 --time --progress=dots --timeout=240 --no-presubmit --outdir=out/riscv64 --variants=exhaustive
```

# Possibly other issues (found when trying to rebuild with V8 15.3) which I'll potentially integrate with the above instructions later. 

1. `../../src/sandbox/testing.cc:53:10: fatal error: 'sanitizer/common_interface_defs.h' file not found`- Later clang versions have this file in the `libclang-rt-dev` package (pulls in an appropriate one e.g. `libclang-rt-20-dev`). On Fedora/RHEL the package would be `compiler-rt` (pulls in e.g. `compiler-rt20`). If you built clang as per the instructions above then go into the top level v8 source directory and `ln -s /<path_to>/llvm-project/compiler-rt/include/sanitizer`
2. BUILD.gn needs an exclusion for `-Wlifetime-safety-permissive` as per some other platforms - add the RISC-V clause: ` && v8_current_cpu != "riscv64"` after `s390x`.
3. TBC on some of the other warnings from unused variables in the `cctest` files. Annoyingly (but understandbly) if I adjust `BUILD.gn` to change the `-D` arguments the whole thing gets rebuilt, which takes ages in my qemu environment.
4. If you want to build without snapshot support for any reason (I had a conflict at one point betweet the V8 version and the snapshot version) then add `v8_use_external_startup_data=false` to the `--args` option of `gn gen`
5. Compilation issue in src/heap/mutable-page.cc with `static_assert(kOffsetOfFirstFastField / std::hardware_destructive_interference_size == kOffsetOfLastFastField / std::hardware_destructive_interference_size);` in main (August 4th commit `ea9c016f26a` - Fails on RISC-V - comment out for now and also remove definition of `kOffsetOfFirstFastField` as it will error as unused). Or better still just use `git revert 16d931dfef996397201c0615610f226283f0f824`.
