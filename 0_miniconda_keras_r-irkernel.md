miniconda
conda create -n tf3 pip python=3.5

conda install keras

%windir%\System32\cmd.exe "/K" C:\ProgramData\Miniconda3\Scripts\activate.bat C:\ProgramData\Miniconda3


## 관리자모드로 Anaconda Prompt를 실행한다.

pip를 upgrade <===  Anaconda Prompt  에서 
$ pip install --upgrade pip

$ conda update conda 
$ conda update --all
$ conda update anaconda 


conda install -c conda-forge keras

conda install -c conda-forge r-irkernel    << jupyter에서 r사용

conda install -c conda-forge Pillow

 이 설치만으로 R을 바로 Jupyter에서 사용할 수 있다.

 C:\ProgramData\Miniconda3\Scripts

C:\ProgramData\Miniconda3\envs\TF3\Scripts\jupyter-notebook.exe

C:\ProgramData\Miniconda3\envs\TF3\Scripts
conda install -c conda-forge jupyter