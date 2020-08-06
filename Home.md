# Welcome to the step240-2020 wiki!

## LLVM Buildbot
http://lab.llvm.org:8011/ _--_ Home

http://lab.llvm.org:8011/buildslaves _--_ Worker list

***
### JSON acquisition
http://lab.llvm.org:8011/json/help

A few JSON examples:
[fuchsia](http://lab.llvm.org:8011/json/builders/fuchsia-x86_64-linux/builds/9320?as_text=1)
[debian-singlethreaded](http://lab.llvm.org:8011/json/builders/libcxx-libcxxabi-singlethreaded-x86_64-linux-debian/builds/2227?as_text=1)
[mlir-nvidia](http://lab.llvm.org:8011/json/builders/mlir-nvidia/builds/6403?as_text=1)
[linux-clang-cmake-avx2](http://lab.llvm.org:8011/json/builders/clang-cmake-x86_64-avx2-linux/builds/15755?as_text=1)

Note that these JSONs can be downloaded as .json using "?as_text=0".

***
Extracting the log links seems to be done using jsonObject["logs"], returning an array of (Log name, Log link).