The steps to use the Socetnet2isis script are:

1. Clone the GitHub repo for plio (https://github.com/USGS-Astrogeology/plio)
2. Run the command 'python setup.py install' while in your local directory for plio
3. Navigate to the ~/plio/bin directory
4. Run the command 'socetnet2isis cnet_file e_radius p_radius cub_path cub_extension cub_list out_gpf'
5. This will produce a gpf file and N amount of ipf files where N is the number of cub files

<h1>Required Arguments</h1>

<b>cnet_file</b>: Path to an isis control network. <br>
<b>e_radius</b>: The semimajor radius of a given target. <br>
<b>p_radius</b>: The semiminor radius of a given target. <br>
<b>cub_path</b>: Path to the cub files associated with a control network. <br>
<b>cub_extension</b>: Extension for all cubes. <br>
<b>cub_list</b>: Path to a list file of all cubes being used. <br>
<b>out_gpf</b>: Path to save location of gpf file and new ipf files. <br>

<h1>Optional Arguments</h1>

<b>adjusted</b>: Flag for saving apriori values or adjusted values
<br>

<h1>Example call</h1>

<b>socetnet2isis mars.net 1.524 1.31 /home/path/cubs/ .mars.cub cub_list.lst /home/path/gpfs/ --adjusted</b>