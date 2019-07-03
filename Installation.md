## Ubuntu
1. install dependencies and build
```bash
sudo apt-get install python fftw3-dev libblas3 liblapack3 libarmadillo-dev -y
pip3 install -r requirements.txt
python3 setup.py build
```

## Mac OS X
1. download FFTW3 and install it.
```bash
wget http://www.fftw.org/fftw-3.3.8.tar.gz
tar xvf fftw-3.3.8.tar.gz
cd fftw-3.3.8
./configure
make -j8
sudo make install
```

2. install dependencies using brew and pip
```bash
xcode-select --install
brew install armadillo openblas lapack
pip3 install -r requirements.txt
```

3. build library
```bash
python3 setup.py build
```