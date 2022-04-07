
1. Must be able to regrid individual restart
2. Must be able to regrid whole set GEOS restarts
3. Must use yaml config file as input
4. Must use wizard to generate the yaml config file
5. Must be a script that combines wizard and regrid.py
6. Wizard must provide sensible default parameters for all regriders

Now the python version of regrid tool is ready for test.( branch feature/wjiang/add_regrid_py)
This tool includes a group of files:

1. regrid.py -- main driver
2. regrid_questions.py -- questionary for users
3. regrid_params.py -- convert answers from questionary to config yaml file
4. regrid_params.tpl -- template for regrid_param.py to generate config yaml file
5. regrid_upper.py -- regrid upper air restarts
6. regrid_lake_landice_saltwater.py -- regrid lake, landice and saltwater
7. regrid_catchment.py -- regrid catchment restarts
8. regrid_analysis.py -- regrid analysis restarts

To run this tool, users need to source g5_modules and load module load python/GEOSpyD/Min4.9.2_py3.9 .
To prepare for the restart files, users should copy the upper air restarts, surface restarts
and analysis restarts to 'upperair', 'surface' and 'analysis' sub-directories of rst_dir, respectively. If the restarts are from MERRA-2, this step is omitted.
There are two ways to use this script to regrid restarts. 
1. Use questionary to convert template regrid_params.tpl to regrid_params.ymal and regrid.

   ./regrid.py 
2. Use a config file to regrid.
 
   ./regrid.py -c my_config.yaml 
3. Users can regrid individual groups of restart files by running regrid_upper.py, regrid_lake_landice_saltwater.py, regrid_analysis.py and regrid_catchment.py. Those scripts use regrid_params.yaml and regrid.


