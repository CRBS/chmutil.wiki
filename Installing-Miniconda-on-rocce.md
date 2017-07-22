[conda]: https://conda.io/miniconda.html
[rocce]: http://nbcr.ucsd.edu/wiki/index.php/Computing_Resources_Available_to_Collaborators

chmutil requires Python 2.6/2.7/3 with **pip**. On [Rocce][rocce] python exists, but **pip** is missing. To get around this one can install [Conda][conda] or in the instructions below [Miniconda][conda] which is a stripped down version of Python with **pip** 

## Step 1 Log into [Rocce][rocce] if not already connected.

```Bash
ssh <user yourname>@rocce.ucsd.edu
```

## Step 2 Download Miniconda and make script executable

**NOTE:** To verify a valid package one can check the md5sum of the downloaded file with md5sum here: https://repo.continuum.io/miniconda/

Copy the text below and paste it into terminal connected to Rocce to download Miniconda and install it.

```Bash
wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh
bash Miniconda2-latest-Linux-x86_64.sh
```

* The above command will ask you to review a license. Be sure to type **yes** when prompted. 

* You will be prompted 2 more times about install location and updating your environment, just hit enter to use the default values.

## Step 3 Update path to include Miniconda install

Copy the text below and paste it into terminal connected to Rocce to update environment to include Miniconda in your path.

```Bash
echo 'export PATH="$HOME/miniconda2/bin:$HOME/.local/bin:$PATH"' >> ~/.bash_profile
echo 'export LC_ALL=C' >> ~/.bash_profile
source ~/.bash_profile
```

