```
# -*- coding: utf-8 -*-
#pip install numpy-stl
from stl import mesh
import math
def main():
    #https://cvtech.cc/numpy-stl/
    data = mesh.Mesh.from_file('hoge.stl')
    data.rotate([1.0, 0.0, 0.0], math.radians(-90))
    data.save("hoge_rot.stl")



if __name__ == '__main__':
    main()
```