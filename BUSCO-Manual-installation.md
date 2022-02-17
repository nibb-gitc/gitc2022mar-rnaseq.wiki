### Miniconda で BUSCOがインストールできない場合 (for Mac)

[BUSCO](https://busco.ezlab.org/busco_userguide.html) の、**Manual installation**　を実行する

> Supported OS
> BUSCO is being developed and tested on multiple distributions of Linux (e.g. Arch Linux, CentOS, Ubuntu). 
> We do not support MacOS but BUSCO should work on it, 
> although Augustus seems to cause troubles on some BSD-derived systems, including MacOS.  
> Consider the Docker container if you work on incompatible environments.

↑ ということだし、長丁場なので無理にインストールする必要はない。もちろんDockerにチャレンジいただいてもOK

#### Augustusインストール
```
brew install augustus
```


#### pythonのライブラリをインストール
```
pip3 install pandas
pip3 install biopython
pip3 install sepp
```

#### Prodigal インストール
```
brew install prodigal
```

#### HMMER インストール
```
brew install hmmer
```

#### BUSCO インストール
```
git clone https://gitlab.com/ezlab/busco.git
cd busco/
python3 setup.py install
```

