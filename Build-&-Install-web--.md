## Install instructions for Web++


### Arch Linux

```bash
sudo pacman -Syu
sudo pacman -S boost brotli zlib rapidjson fmt gtest
git clone https://github.com/the-moisrex/webpp.git --recursive # actually the --recursive is optional
cd webpp
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Debug ..
make webpp-test
make webpp-bin
```