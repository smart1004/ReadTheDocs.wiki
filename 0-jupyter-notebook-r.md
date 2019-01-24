http://yahwang.tk/posts/27
 
# R을 따로 설치한 경우
R에서 실행해야할 코드는 Rstudio가 아닌 R 자체에서 사용해야 한다.

Windows 10
install.packages('devtools')
devtools::install_github('IRkernel/IRkernel')
IRkernel::installspec()


> IRkernel::installspec()
Error in IRkernel::installspec() :
  jupyter-client has to be installed but "jupyter kernelspec --version" exited with code 127.
: ():
 '"jupyter" kernelspec --version'   127
 
----------------------
이럴 경우에는 환경변수 PATH에 anaconda를 추가해야 한다.

내 PC - 우클릭 - 속성 - 고급 시스템 설정 - 환경 변수 - 시스템 변수 중 Path 편집

Anaconda(Miniconda) 설치 경로 + @ 총 3가지를 지정해준다.

C:\ProgramData\psc_env\Scripts;
C:\ProgramData\psc_env\Lib\site-packages;
C:\ProgramData\psc_env\Lib;


다시 IRkernel::installspec()을 실행하면 된다.

참고 : 환경변수를 지정하고 나면 anaconda prompt가 아닌 cmd에서도 conda 명령어를 사용할 수 있다. 
