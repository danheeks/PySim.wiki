## To build PySim ##
First build PyCAD https://github.com/danheeks/PyCAD/blob/master/README.md
### Fetch sources ###
At the same folder level as PyCAD, so that it can do sys.path.append and import all the PyCAD python files.
```
git clone https://github.com/danheeks/PySim.git
```

### build sim python module ###
```
cd PySim/Sim
mkdir build
cd build
cmake ..
make
cd ../../
cp Sim/build/sim.so ./
```

### run it ###
```
python3 test.py
```