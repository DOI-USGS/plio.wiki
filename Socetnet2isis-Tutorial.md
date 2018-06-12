The steps to use the Socetnet2isis script are:

1. Clone the GitHub repo for plio (https://github.com/USGS-Astrogeology/plio)
2. Run the command 'python setup.py install' while in your local directory for plio
3. Run the command 'socetnet2isis at_file cub_file_path extension target_name --outpath'
4. This will produce a .net file with the name after the --outpath argument

<h1>Required Arguments</h1><br>
<ul>
  <li><b>at_file</b>: Path to the .atf file for a project. <br></li>
  <li><b>cub_file_path</b>: Path to cube files related to ipf files. <br></li>
  <li><b>extension</b>: Extension for all cubes being used. i.e. .8bit.cub. <br></li>
  <li><b>target_name</b>: Name of the target body used in the control net. <br></li>
</ul> 


<h1>Optional Arguments</h1>

<ul>
  <li><b>outpath</b>: Directory for the control network to be output to which has the same name as the .atf file.</li>
</ul> 
<br>

<h1>Example call</h1>

<b>socetnet2isis mars.atf /home/mars/cubs/ .mars.cub Mars --outpath /home/mars/</b>

This will produce a X.net file where X is the same name as the .atf file in the folder /home/mars/ . 