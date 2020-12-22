# Install

Set CPLUS_INCLUDE_PATH.
In .bashrc
```
export CPLUS_INCLUDE_PATH="[jis-home]/src/jis/pixsim/include
```
In .cshrc
```
setenv CPLUS_INCLUDE_PATH [jis-home]/src/jis/pixsim/include
```
Then type them:
```
git clone https://github.com/JASMINE-Mission/jasmine-imagesim.git
cd jasmine-imagesim
python setup.py install
```

# 200 plates w/ transit signals
Change params/template/det.json as properly
```
 "dirname": "/home/kamizuka/jasmine-imagesim/src/jis/pixsim/data/intrapix",
```

```
cd bin
sh test_light.sh
```

Wait ~ 1 hour!

