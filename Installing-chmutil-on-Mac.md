[six]: https://pypi.python.org/pypi/six
[python]: https://www.python.org/
[pip]: https://packaging.python.org/tutorials/installing-packages/#install-pip-setuptools-and-wheel

The instructions below assume [Python][python] and [pip][pip] are installed. 

#### Open a terminal and run the following command

```Bash
sudo pip install chmutil
```


#### NOTE:
If installation fails with error about upgrading/installing the [six][six] package one can get around this by directly installing the six package as shown below and then running one of the options above.

```Bash
curl https://pypi.python.org/packages/b3/b2/238e2590826bfdd113244a40d9d3eb26918bd798fc187e2360a8367068db/six-1.10.0.tar.gz#md5=34eed507548117b2ab523ab14b2f8b55 > six-1.10.0.tar.gz
tar -zxf six-1.10.0.tar.gz
cd six-1.10.0
sudo python setup.py install
```
Other solutions to this issue can also be found here:
https://stackoverflow.com/questions/29485741/unable-to-upgrade-python-six-package-in-mac-osx-10-10-2

