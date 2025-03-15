When I ran `python3 ./build.py --sst --debug -j$(nproc)` the `build.py` defaulted to `Python2`. So I had to add `alias python=python3` to `~/.bashrc`.

Scons might be using `python2` by default add `alias scons="python3 $(which scons)"` to `~/.bashrc` for `Python3`
