## Homebrew가 설치 되어야 함.
슬랙에서 검색.

## minikube 설치
~~~console
$ brew install minikube
~~~

## minikube 시작하기(클러스터에서는 버츄얼 박스와 실행)
~~~console
$ minikube start --driver=virtualbox
~~~

## 42Mac 용량 제안으로 goinfre에 minikube 옮기기(자리가 바뀔때 마다 해줘야 할 수도 있음)
~~~console
$ mv .minikube goinfre/minikube
$ ln -s goinfre/minikube/ .minikube
$ minikube delete
$ minikube start --driver=virtualbox
~~~