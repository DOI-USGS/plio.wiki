The steps to use the Socetnet2isis script are:

1. Clone the GitHub repo for plio (https://github.com/USGS-Astrogeology/plio)
2. Run the command 'python setup.py install' while in your local directory for plio
3. Navigate to the ~/plio/bin directory
4. Run the command 'python socetnet2isis at_file cub_file_path extension target_name --outpath'
5. This will return the 

<h1>Required Arguments</h2>
<b>at_file</b><br>: The .atf file associated with your Socet project
<b>cub_file_path</b><br>: The path to the .cub files you are working with
<b>extension</b><br>: The extension of the cub files i.e something.8bit.cub, where .8bit.cub is the extension
<b>target_name</b><br>: The name of the target body i.e. Mars

<h1>Option Arguments</h1>
<b>outpath</b>: The name of the .net file i.e. if outpath is set to something you would get a something.net file

Example call:

socetnet2isis mars.atf /home/mars/cubs/ .mars.cub Mars 