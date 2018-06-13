The steps to use the Socetnet2isis script are:

1. Clone the GitHub repo for plio (https://github.com/USGS-Astrogeology/plio)
2. Run the command 'python setup.py install' while in your local directory for plio
3. Run the command 'socetnet2isis cnet_file e_radius p_radius cub_path cub_extension cub_list out_gpf'
4. This will produce a gpf file and N amount of ipf files where N is the number of cub files

<h1>Required Arguments</h1>
<ul>
  <li><b>cnet_file</b>: Path to an isis control network. <br></li>
  <li><b>e_radius</b>: The eccentricity of a given body target. <br></li>
  <li><b>p_radius</b>: The semiminor radius of a given target. <br></li>
  <li><b>cub_path</b>: Path to the cub files associated with a control network. <br></li>
  <li><b>cub_extension</b>: Extension for all cubes. <br></li>
  <li><b>cub_list</b>: Path to a list file of all cubes being used. <br></li>
  <li><b>out_gpf</b>: Path to save location of gpf file and new ipf files. <br></li>
</ul> 

<h1>Optional Arguments</h1>

<ul>
  <li><b>adjusted</b>: Flag for saving apriori values or adjusted values.</li>
</ul>

<h1>Example call</h1>

<b>socetnet2isis mars.net 1.524 1.31 /home/cubs/ .mars.cub cub_list.lst /home/gpfs/</b>