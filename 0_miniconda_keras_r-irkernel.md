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


Jupyter notebook 기본 경로 변경 방법

Anaconda Prompt를 관리자 권한으로 실행하기
jupyter notebook --generate-config 입력
(사용자 폴더에 .jupyter/jupyter_notebook_config.py 파일이 생성됨)
사용자 폴더에 .jupyter 폴더 진입
jupyter_notebook_config.py 열기(메모장 등을 이용해서 열기)
#c.NotebookApp.notebook_dir = '' 열찾기 ( 일일이 문장을 검색하지는 않겠지, 방법은 알아서 )
주석(#)제거
'' 란 안에 원하는 폴더의 절대 경로 삽입. (c:\project)
저장 후 jupyter notebook 재실행
