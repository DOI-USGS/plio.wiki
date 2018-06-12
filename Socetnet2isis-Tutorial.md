The steps to use the Socetnet2isis script are:

1. Clone the GitHub repo for plio (https://github.com/USGS-Astrogeology/plio)
2. Run the command 'python setup.py install' while in your local directory for plio
3. Navigate to the ~/plio/bin directory
4. Run the command 'python socetnet2isis at_file cub_file_path extension target_name --outpath'
5. This will produce a .net file with the name after the --outpath argument

<h1>Required Arguments</h1><br>
<b>at_file</b>: The .atf file associated with your Socet project <br>
<b>cub_file_path</b>: The path to the .cub files you are working with <br>
<b>extension</b>: The extension of the cub files i.e something.8bit.cub where .8bit.cub is the extension <br>
<b>target_name</b>: The name of the target body i.e. Mars <br>

<h1>Optional Arguments</h1>
<b>outpath</b>: The name of the .net file i.e. if outpath is set to something you would get a something.net file
<br>

<h1>Example call</h1>

<b>socetnet2isis mars.atf /home/mars/cubs/ .mars.cub Mars --outpath mars</b>