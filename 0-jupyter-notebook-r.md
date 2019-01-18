
conda jupyter remove kernel


---
Anaconda 환경에서 R 설치
conda를 활용하여 R과 IRkernel을 동시에 설치한다.

-
conda install r-irkernel <<<< 패키지 충돌 등이 존재한다.
이 설치만으로 R을 바로 Jupyter에서 사용할 수 있다.


http://yahwang.tk/posts/27

아래 위치에서 r.exe를 실행하고, 즉 도스커맨드 창(터미널)에서 실행해야 한다.

C:\Program Files\R\R-3.4.4\bin
다음 명령을 실행하면 된다.
install.packages('devtools')
devtools::install_github('IRkernel/IRkernel')

> IRkernel::installspec()
[InstallKernelSpec] Installed kernelspec ir in C:\Users\kusun\AppData\Roaming\jupyter\kernels\ir

C:\ProgramData\Anaconda3\envs\pytorch\Scripts\jupyter-notebook.exe --kernel=ir

-----------



https://pygot.wordpress.com/2017/09/09/r-package-install-from-github-with-devtools/

https://github.com/IRkernel/IRkernel

Jupyter notebook에서 R을 이용하기 (IRkernel) :: Deep Play
https://3months.tistory.com/332

2018. 10. 5. - 다음 devtools를 이용해 IRkernel을 설치합니다. 

devtools::install_github('IRkernel/IRkernel'). # or devtools::install_local('IRkernel-master.tar.gz').
 
Anaconda를 이용하여 R 설치하기

R을 따로 설치한 경우
R에서 실행해야할 코드는 Rstudio가 아닌 R 자체에서 사용해야 한다.

Windows 10
install.packages('devtools')
devtools::install_github('IRkernel/IRkernel')
IRkernel::installspec()

IRkernel::installspec() 실행 시 다음과 같은 오류가 생길 수 있다.

Error in IRkernel::installspec() :
jupyter-client has to be installed but “jupyter kernelspec –version” exited with code 127.

이럴 경우에는 환경변수 PATH에 anaconda를 추가해야 한다.
내 PC - 우클릭 - 속성 - 고급 시스템 설정 - 환경 변수 - 시스템 변수 중 Path 편집

Anaconda(Miniconda) 설치 경로 + @ 총 3가지를 지정해준다.
anacondapath

C:\ProgramData\Anaconda3\envs\TF;
C:\ProgramData\Anaconda3\envs\TF\Library\bin;
C:\ProgramData\Anaconda3\envs\TF\Scripts;

다시 IRkernel::installspec()을 실행하면 된다.

참고 : 환경변수를 지정하고 나면 anaconda prompt가 아닌 cmd에서도 conda 명령어를 사용할 수 있다.


http://yahwang.tk/posts/27   <<< 좋다. 굿

Anaconda 환경에서 R 설치
conda를 활용하여 R과 IRkernel을 동시에 설치한다.

conda install r-irkernel
이 설치만으로 R을 바로 Jupyter에서 사용할 수 있다.


----

http://goodtogreate.tistory.com/entry/Jupyter-Notebook%EC%9C%BC%EB%A1%9C-R-%EC%8B%A4%ED%96%89



jupyter-notebook r

https://datascienceschool.net/view-notebook/867d2d5bbafa491a807ffa7c0eb60f81/

Jupyter notebook에서 R을 이용하기 (IRkernel)    
https://3months.tistory.com/332   
