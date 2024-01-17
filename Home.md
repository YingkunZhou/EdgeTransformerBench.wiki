Welcome to the EdgeTransformerPerf wiki!

# Linux/Ubuntu prerequisite

- [Ubuntu](https://apt.llvm.org/) >= 20.04
- [with >= GLIBCXX_3.4.28](https://ubuntu.pkgs.org/20.04/ubuntu-updates-main-arm64/libstdc++6_10.5.0-1ubuntu1~20.04_arm64.deb.html)

```bash
wget http://ports.ubuntu.com/pool/main/g/gcc-10/libstdc++6_10.5.0-1ubuntu1\~20.04_arm64.deb
sudo dpkg -i libstdc++6_10.5.0-1ubuntu1~20.04_arm64.deb
```

we use clang-16 as default compiler toolchain to build DNN frameworks, like NCNN, MNN, etc. 

```bash
export CC=/usr/bin/clang-16
export CXX=/usr/bin/clang++-16
```

<details>
<summary>/etc/apt/sources.list</summary>

```apt
deb http://apt.llvm.org/focal/ llvm-toolchain-focal main
deb-src http://apt.llvm.org/focal/ llvm-toolchain-focal main
# 16
deb http://apt.llvm.org/focal/ llvm-toolchain-focal-16 main
deb-src http://apt.llvm.org/focal/ llvm-toolchain-focal-16 main
# 17
deb http://apt.llvm.org/focal/ llvm-toolchain-focal-17 main
deb-src http://apt.llvm.org/focal/ llvm-toolchain-focal-17 main
```

```bash
sudo -E apt update
LLVM_VERSION=16
sudo -E apt install libclang-${LLVM_VERSION}-dev clang-${LLVM_VERSION} llvm-${LLVM_VERSION} libclang-cpp${LLVM_VERSION}-dev libclang-cpp${LLVM_VERSION} llvm-${LLVM_VERSION}-dev libomp-${LLVM_VERSION}-dev 
```
</details>
