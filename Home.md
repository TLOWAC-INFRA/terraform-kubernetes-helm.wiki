Welcome to the terraform-kubernetes wiki!

- 프로젝트 구조 참고 : https://github.com/Artemmkin/terraform-kubernetes
- Helm Chart 구성 참고 : https://www.youtube.com/watch?v=d2KYexWLTZE
- k8s & helm 구성 참고 : https://www.youtube.com/watch?v=mzdFK8re_ig 
- helm 설명 영상 : https://www.youtube.com/watch?v=m7iZtjeIHJw
- helm chart repo 구성 및 CI/CD 구성 참고 : https://happycloud-lee.tistory.com/5



## infra 구성시 유용한 도구 리스트
### [tfenv](https://github.com/tfutils/tfenv)
terraform version manager 로 terraform 의 버전 관리를 보다 쉽게 할 수 있다. 

### [Helm](https://github.com/helm/helm)
k8s package manager 로 동일한 스펙의 k8s 컴포넌트들을 ( 예 : pod, service, configMap 등 ) input value 만 다르게 생성하는 경우.
Helm 을 사용하여 중복되는 컴포넌트 스펙 문서 ( pod.yaml, service.yaml, configMap 등 ) 들을 줄일 수 있다. 
( Helm 을 사용하게 되는 경우 k create pod, k apply -f pod.yaml 과 같은 명령어 대신에 helm 명령어를 사용해야한다. )

**명령어 : **
```bash 
// helm chart 로 작성한 내용을 실제 k8s cluster 에 반영하기 위한 명령어
helm install myApp

// helm chart 를 수정한 뒤 수정한 내용을 반영하기 위한 명령어
helm upgrade myApp 
```