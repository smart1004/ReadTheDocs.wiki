http://yahwang.tk/posts/27
 
# R을 따로 설치한 경우
R에서 실행해야할 코드는 Rstudio가 아닌 R 자체에서 사용해야 한다.

Windows 10
install.packages('devtools')
devtools::install_github('IRkernel/IRkernel')
IRkernel::installspec()

Python -m pip install --upgrade pip


Quoting from https://pip.pypa.io/en/stable/user_guide/#config-file

On Windows the configuration file is %APPDATA%\pip\pip.ini.

C:\Users\poscouser\AppData\Roaming\pip

C:\Users\poscouser\AppData\Roaming\Python\Python36\Scripts



py -m virtualenv C:\ProgramData\venv36_2

C:\ProgramData\venv36_2\Scripts\activate

C:\Program Files\R\R-3.5.1\bin\x64

# R을 따로 설치한 경우
R에서 실행해야할 코드는 Rstudio가 아닌 R 자체에서 사용해야 한다.
https://irkernel.github.io/installation/

# Windows 10
install.packages('devtools')
#devtools::install_github('IRkernel/IRkernel')
install.packages('IRkernel')  # Don’t forget step 2/2!
IRkernel::installspec()

----------------------
이럴 경우에는 환경변수 PATH에 anaconda를 추가해야 한다.

내 PC - 우클릭 - 속성 - 고급 시스템 설정 - 환경 변수 - 시스템 변수 중 Path 편집

venv/ Anaconda(Miniconda) 설치 경로 + @ 총 3가지를 지정해준다.

C:\ProgramData\venv36_2\Scripts;
C:\ProgramData\venv36_2\Lib\site-packages;
C:\ProgramData\venv36_2\Lib;
C:\ProgramData\venv36_2\Lib\site-packages\jupyter_client

C:\ProgramData\venv36_2\
 
 
 > IRkernel::installspec()
[InstallKernelSpec] Installed kernelspec ir in C:\Users\poscouser\AppData\Roaming\jupyter\kernels\ir

(venv36_2) poscouser@POSCOPO-A3EK623 C:\Users\poscouser
# cd C:\Program Files\R\R-3.5.1\bin\x64

(venv36_2) poscouser@POSCOPO-A3EK623 C:\Program Files\R\R-3.5.1\bin\x64
# r
 