dplyr

https://wsyang.com/2014/02/introduction-to-dplyr/

print(paste0("fibo(", n - 1, ") + fibo(", n - 2, ")"))


[R Programming] which함수 사용하기

which함수는 조건에 맞는 데이터 자체를 선택하거나 아니면 데이터들 있는 위치 주소를
알고자 할 때 사용합니다.


#which함수 사용하기
#iris의 데이셋 구조를 확인한다.
head(iris)
str(iris)
#전체 데이터가 150임을 확인했다.
length(iris$Sepal.Length)
iris$Sepal.Length

#Sepal.Length가 7이상인 데이터들 자체를 선택했다.
iris$Sepal.Length[which(iris$Sepal.Length>7)]
#Sepal.Length가 7이상인 데이터들의 주소를 선택했다.
which(iris$Sepal.Length>7)