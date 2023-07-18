This page has the WBM Tutorial instructions for the WBM User Community Meeting held at UNH on July 18 - 19, 2023

These instructions are written for users with user accounts on the UNH Server "rapid", with a direct installation of WBM.


WBM Tutorial
July 18, 10:30 – 12:00

**1.	Logging in and navigating to your home area**

Log in to Rapid:
> ssh -X username@rapid.sr.unh.edu

If you have never logged into Rapid before, type the default password (provided in-person at the meeting).  Then type "passwd" and the system will prompt you to set a unique password. You will need to type this unique password twice.

You will automatically start in your home area, located here:

> /net/nfs/rapid/data/WBM_community_workshop_2023/home/username/

Look at the files in your home area:
ls -lh

You should see this directory structure:

model/  

wbm_output/

spool/  

utilities/

wbm_init/  
 
WBM_run_state/

Take a look at what files are in each folder:

> ls model/

> ls wbm_output/


**2.	Edit the WBM test.init file so it can write output to your home directory**

Navigate to the wbm_init/ folder

> cd wbm_init

Open test.init for viewing:

> gedit test.init 

This simple test file contains the minimum inputs required for WBM to run. 

On Line 6, there is a directory path for output.  Replace the word “test” with your home area. For example, change:

/net/nfs/rapid/data/WBM_community_workshop_2023/home/**test**/wbm_output/WBM_test 

to:

/net/nfs/rapid/data/WBM_community_workshop_2023/home/**dh1224**/wbm_output/WBM_test
 
Be sure to save the test.init file!

**3.	Run the simple test case**

Navigate up one level in the directory structure:

> cd ..

Call wbm.pl, and give it the test.init file you just edited:

> model/wbm.pl -v wbm_init/test.init 

the “-v” flag turns on verbose mode, and makes the model summary output print to the screen

Check that the end-of-year summary matches these values:

> Summary for Year 2000:

>   RffPls-Gl/Precip Yr = (8.24 / 15.84), 52.03 % 

>   RunoffPls-Dischg Yr = (8.24 - 8.21), 0.03 km3

>   ET Non/Irr/Rfd   Yr = (7.60 / 0.00 / 0.00) km3

>   Surface W Storage   =  38.39 km3

>   Grndwater Storage   =  0.65 km


**4.	Look at the output**

Navigate to the wbm_output directory within your home area (this is where you told the model to put the output!):

> ls wbm_output/

You should now see a directory called WBM_test/

Look at the contents:

> ls wbm_output/WBM_test/

You should see the following files and directories:

> build_spool_batch.pl   # script that converted input data into binary format

> daily/                              # directory with daily gridded model results

> monthly/                        # directory with monthly average gridded model results

> yearly/                            # directory with yearly average gridded model results

>climatology/                  # directory with daily, monthly, and yearly averages over the entire model simulation period (for example, if the model ran for 10 years, then these are 10-year averages).

>init_files/  			# a copy of test.init and all the data_init files input for this simulation

>test.log    			# log file of the simulation 

>cell_area/    		  # gridded files of grid cell area, upstream area, and soil area

>PostProcessing.pl 	# script that converts daily to other time series files

>PostProcessing.log	 	# log file from PostProcessing.pl  

>test.MT.csv			# tab-separated file of all input and output variables
 
>EarthAtlas_discharge.url  	 # used to make website showing modeled discharge. Currently only works for simulation output on UNH servers

>EarthAtlas_runoff.url     	# used to make website showing modeled runoff. Currently only works for simulation output on UNH servers

You can use any utility that will read .nc files to view the gridded model output. For a quick look, use the following:

>ncview wbm_output/WBM_test/daily/wbm_2000.nc

Click on either runoff or discharge in the GUI that pops up to see the model results.

Also look at the log file:

>gedit wbm_output/WBM_test/test.log

Congratulations, you have completed the first WBM test run!


**5.	Modify the test model simulation**

a.	Add a new output variable to the simulation

All possible output variables for WBM are listed in two places:

1. /net/nfs/rapid/data/WBM_community_workshop_2023/WBM_dataCube_expand.csv

I recommend downloading this file to your local machine for viewing

2. In model/wbm.pl, starting on line 3385: ### Data Output Section: Save WBM results ###

Open the file wbm_init/test.init

Line 17 has the key “Output_vars”. Add new output variables to this list. The list is space-delimited, so any space character (space, tab, or new line) works. Don’t add a comma or any other character delimeter to the list. 

Run wbm.pl with -rm flag. This flag removes the old results

>model/wbm.pl -rm -v wbm_init/test.init 

A few tests to try out: 

Test 1: What happens if you run without the -rm flag?

Test 2: What happens if you add a variable name that isn’t a WBM output variable?

Test 3: What happens if you add the variable irrigationGross, and run without the -rm flag?

Test 4: What happens if you add the variable irrigationGross, and run with the -rm flag?


b.	Add new inputs to the simulation

Open the file wbm_init/test.init

Also open the file WBM_Usage_and_Input_Reference.xlsx

The Input Keys in column A of WBM_Usage_and_Input_Reference.xlsx are all options for input sections to a wbm.init file
Input sections have the following format:

Input_key => ‘single argument’,

Or

Input_key => { block_input_key => ‘argument’,
		block_input_key => ‘argument’
	            },

Where column B of WBM_Usage_and_Input_Reference.xlsx says “Block statement or init file path”, you can either enter all the arguments directly into the test.init file, or you can put the full block into a single metadata.init file, then enter that metadata.init file as a single argument.

Add reservoirs to test.init by using a metadata.init file as a single argument
Look at this file:

/net/nfs/rapid/data/WBM_community_workshop_2023/data_init/dams/HydConDams_Global_v2.0.init

In addition to all required input fields, it also has an Author, Citation, URL, and DOI 

Enter the reservoir file into test.init:

Reservoirs	=> ‘/net/nfs/rapid/data/WBM_community_workshop_2023/data_init/dams/HydConDams_Global_v2.0.init’,

Run test.init again, using the -rm flag

Notice that a Reservoir initialization summary prints to the screen and the log file 

Add a block input for irrigated crops:

landCollapse	=> 'average',   # this single argument entry is required when using crop inputs 

Irrigation	=>  {

          CropAreaFrac	=> ,

          CropParFile	=> '/net/nfs/rapid/data/WBM_community_workshop_2023/data_init/crops/MIRCA2000_average_landCoverParameters.csv',	

          ExtraCoeff	=> 1,

          IrrEfficiency	=> ,

          Order		=> 1,

          ReturnCoeff	=> 0.5,

          SearchDist	=> 100

        },

Find the metadata.init files for CropAreaPrac and IrrEfficiency in /net/nfs/rapid/data/WBM_community_workshop_2023/data_init/

Run test.init again, with the -rm flag

What is different this time? 

Run time?

Output directories?

You probably noticed that the run time for the first year of spinup was very slow.  This is because the model had to write binary input files for all the crop inputs. To speed up simulation times, you can pre-build the binary input files by using the -noRun flag on WBM:

>model/wbm.pl -noRun wbm_init/test.init

The -noRun flag will trigger WBM to make all the binary files required for test.init, but the simulation will not be run. You can check that all your input files have been added to spool/, then run the model normally:

>model/wbm.pl -v wbm_init/test.init


c.	Extend the time period of the simulation

Open test.init

Change Run_End to 2001-12-31

Run test.init again, without the -rm flag:

>model/wbm.pl -v wbm_init/test.init

At what time step did the model run start?

d.	Launch a new WBM simulation, using the end state of the test simulation

In wbm_init/ create a new file by copying test.init to a new name:

>cp wbm_init/test.init wbm_init/test2.init

Edit the new file’s ID and Output_dir with a new name

Make the simulation start Jan 1 of 2002 and end Dec 31 of 2002

Edit the Spinpup block:

Spinup		=>  {

          Loops		=> ,

          Start		=> '',

          End		=> '',

          State_ID      	=> 'test',

          Force_ID_Date	=> ''

        },

Run your new simulation:

>model/wbm.pl -v wbm_init/test2.init

This statement will be printed to the screen and the log file:

>Previous run state files are read! Resume date is 2002-01-01.


**6.	Look at model/WBM.conf**

VERY IMPORTANT: WBM.conf is a required companion file to wbm.pl

Open WBM.conf:

>gedit model/WBM.conf

The top 2 sections (lines 1 – 21) contain REQUIRED file paths for WBM to run. 

Notice spool_dir is set to a file path in YOUR home area. This means that the input binary files are stored locally for you. 


**7.	The -h flag is very useful!**

model/wbm.pl -h

Usage:
	wbm.pl [-h] [-v] [-bd|by|bm] [-test] [-noRun] [-rm] [-rmSpool] [-bldSpool N_FORKS [NC]] [-noOutput] [-noState] [-dState] [-t THREADS] [-tz THREAD_SIZE] [-sl] [-idump] [-saveDams] [-err] [-spoolDir SPOOL_DIR] [-stateDir STATE_DIR] [-noStateID] RUN_ID

Options:

h		Display this help.

v		Verbose mode.

bd		Perform code benchmarking for daily  intervals.

bm		Perform code benchmark mapping. Pause using "bm.lock" file.

test		Test mode: no output, WBM runs one time step only.

noRun	No run mode: Initialization only, creates auxilary files

		   in the output directory, but allows -bldSpool to work.

rm		Remove and do not update existing ouput files.

rmSpool	Remove all this run input spool files. Manual removal
		   of selected files is recommened though.

bldSpool	Build spool files using N_FORKS and optional NC flag.

noOutput	Do not write output files while running full TS of the model.

noState	Do not read or write run state files.

dState	Write  daily run state files. Forces "State_ID" in "Spinup" block.

t		Number of threads to use. Default is 4.

tz		Minimum thread size. Default is 1 Mb.

sl		Use PDL slicing (faster when using many crops).

saveDams	Save subset of dams within this run spatial domain.

err		Print all GDAL relevant STDERR to screen for debugging.

spoolDir	Overwrite path to spool     directory defined in the WBM.conf file.

stateDir	Overwrite path to run state directory defined in the WBM.conf file.

noStateID	Resume interrupted run for cases with State_ID in use.

Example:

wbm.pl -v -rm -by test

# End of WBM tutorial
