Welcome to the MongeAmpere wiki!

Once you have all the dependencies, as explained [here](InstallingDependencies), building is rather straightforward. 
``` sh
git clone https://github.com/mrgt/MongeAmpere.git
```
Then create a out-of-source build folder:

``` sh
cd path/to/MongeAmpere/..
mkdir MongeAmpere-build && cd MongeAmpere-build
```

Configure and build:

``` sh
cmake ../MongeAmpere
```

``` sh
make
```


