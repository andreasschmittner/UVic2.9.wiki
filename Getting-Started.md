To quickly start using the model you need two things: (1) the base code and (2) a local run directory. The base code is available [here](https://github.com/OSU-CEOAS-Schmittner/UVic2.9). 

Once you've downloaded the base code create your local directory. Examples are available [here (physics only)](https://github.com/OSU-CEOAS-Schmittner/UVic2.9-local) and [here (with BGC)](https://github.com/andreasschmittner/UVicMOBI_fct_npzd_o2_n_fe_ca_caco3_sed).

In your local directory edit the mk.in file. Near the top you need to change the *Version_Directory*, which is the path to the base code on your local machine. In my case the base code is at `/home/aschmitt/models/UVic2.9/git_test/myfork/UVic2.9`, so the first line in the mk.in file looks like this:

`Version_Directory = /home/aschmitt/models/UVic2.9/git_test/myfork/UVic2.9`

