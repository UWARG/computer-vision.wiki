## Linux/Unix
### 1. Install Dependencies
Dependencies: 
- OpenCV - Currently 2.4.x, soon to be 3.0
- Boost - Tested with 1.58, should work with earlier versions
- JsonCpp

### 2. Clone the Repo  
```bash 
git clone https://github.com/UWARG/computer-vision.git
```

### 3. Configure the project with CMake  
It is recommended to build from a separate directory to keep the source tree clean
```bash 
cd computer vision 
mkdir build
cd build
cmake ..
```

### 4. Build
```bash
make
```

Building individual modules
Once the project is configured
```bash
make MODULE_NAME
```
For a list of build targets including Submodules 
```bash
make help
```

Running tests
```bash
make test
```

## Windows
TODO: 

