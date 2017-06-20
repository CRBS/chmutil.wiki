[imod]: http://bio3d.colorado.edu/imod/download.html

Download [IMOD][imod] from: http://bio3d.colorado.edu/imod

or via command line (commands below only work for Linux & mac) and follow installation instructions:

```Bash
wget http://bio3d.colorado.edu/imod/AMD64-RHEL5/imod_4.9.3_RHEL5-64_CUDA3.0.sh
chmod a+x imod_4.9.3_RHEL5-64_CUDA3.0.sh
mkdir ~/bin
./imod_4.9.3_RHEL5-64_CUDA3.0.sh -dir ~/bin/imod -skip
echo ". /home/$USER/bin/imod/IMOD-linux.sh" >> ~/.bash_profile
```