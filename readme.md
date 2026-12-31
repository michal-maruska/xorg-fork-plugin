## This is new home for the Xorg fork plugin

Up to version 3.2.0 this was maintained in
[fork-plugin-core](https://github.com/michal-maruska/fork-plugin)


## Local build

```sh
conan install . --build=missing -s build_type=Release -nr
cmake --preset conan-release
cmake --build  --preset conan-release
```

## install
```sh
DESTDIR=stage cmake --install build/Release
```

*beware*: if the file in system dir is user-owned it will be *overwritten* in-place!
```sh
sudo cmake --install build/Release
```
