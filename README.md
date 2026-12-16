#---------------------------------------------------------------------
README for 'Classifying Frog Species using Vocal Characteristics' - SWBioDTP Data Science Project


This folder contains:


		{ Files }
	
	-> README.md (this document)
	-> 1_Spot-legged_treefrog.csv
	-> 2_Guenther_s_frog.csv
	-> 3_Pointed-tongued_floating_frog.csv
	-> 4_Ornamented_pygmy_frog.csv
	-> report.docx
	-> report.pdf
	-> figures
	-> FINAL_script.ipynb

#The .csv files contain the data that is used in the code, FINAL_script.ipynb. That is: the Subject, Period and 7 measured vocal features of each frog species (see below). These columns are the same across all datasets. Refer to the Reference section at the bottom of this document for file origins.
#report.docx contains the 2 page report on the findings. 
#report.pdf is a redundant file, intended to maintain formatting if the reader is unable to open the .docx file. Its contents do not differ from report.docx.
#figures contains the figures generated from FINAL_script.ipynb and used in report.docx. Additionally, it contains supplementary figures generated from FINAL_script.ipynb but ultimately not used in report.docx.


	{ Dataset Structure & Features }

#In column order, the features are as follows:

	-> Subject (the recorded individuals number)
	-> Period (the period of plane take-off (before, during, after) for which the data was recorded)
	-> Minf (log10 of the minimum frequency)
	-> Maxf (log10 of the maximum frequency)
	-> DF (log10 of the dominant frequency)
	-> CR (call rate)
	-> CD (call duration)
	-> CE (call effort)
	-> MT (measurement threshold)


		{ Units }

#The units for the measured features, described above, are as follows:

	Minf 			Hz
	Maxf			Hz
	DF			Hz
	CR			calls/min
	CD			sec
	CE			sec/min
	MT			dB


		{ Dependencies }

#The dependencies outlined and described within the code (contained in FINAL_script.ipynb), that were not installed upon python installation, were installed using 'pip install' in command prompt. They are:

	-> pandas (https://pandas.pydata.org/)
	-> seaborn (https://seaborn.pydata.org/)
	-> scikit-learn (http://scikit-learn.org/stable/)



		{ Notes & AI statement }

#FINAL_script.ipynb contains more code and data than is reported in report.docx. Another research question is investigated therein, but could not be reported due to the quantity of results. The code that is discussed and used in report.docx is at the beginning of the FINAL_script.ipynb file, and has a clearly marked ending where the data and results beyond do not directly relate to the report.
#The code contained in FINAL_script.ipynb was written and edited in VSCode Version 1.141.0. AI was used to interpret returned errors, or highlight errors within code. AI was not used to write the code within FINAL_script.ipynb, which remains written by the author of report.docx. AI was not used to write README.md.
#The data obtained and reported in report.docx, and presented in FINAL_script.ipynb, was generated independent of the reference paper (see References), any code within, or any additional data presented within, excluding the four files mentioned above.


		{ References }

#The data for this work was obtained from the Dryad Database (https://datadryad.org/dataset/doi:10.5061/dryad.jm63xsjbc), and was previously used in the paper:

Longhui Zhao, Tongliang Wang, Rui Guo, Xiaofei Zhai, Lu Zhou, Jianguo Cui, Jichao Wang,
Differential effect of aircraft noise on the spectral-temporal acoustic characteristics of frog species,
Animal Behaviour,
Volume 182,
2021,
Pages 9-18,
ISSN 0003-3472,
https://doi.org/10.1016/j.anbehav.2021.09.014.
(https://www.sciencedirect.com/science/article/pii/S0003347221003171)

#---------------------------------------------------------------------