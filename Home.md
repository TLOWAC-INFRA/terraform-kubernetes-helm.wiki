Welcome to the terraform-kubernetes wiki!

- 프로젝트 구조 참고 : https://github.com/Artemmkin/terraform-kubernetes
- Helm Chart 구성 참고 : https://www.youtube.com/watch?v=d2KYexWLTZE
- k8s & helm 구성 참고 : https://www.youtube.com/watch?v=mzdFK8re_ig 
- helm 설명 영상 : https://www.youtube.com/watch?v=m7iZtjeIHJw
- helm chart repo 구성 및 CI/CD 구성 참고 : https://happycloud-lee.tistory.com/5

## k8s 플러그인
### [kubetail](https://github.com/johanhaleby/kubetail)
현재 동작하고 있는 POD 의 모든 로그를 출력한다.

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

### [terraform-docs](https://github.com/terraform-docs/terraform-docs/)
> 참고 링크 : https://dev.to/pwd9000/auto-generate-documentation-from-terraform-modules-42bl

terraform 을 사용하여 인프라를 구성하는 경우 사용된 도구들의 버전, Provider, Module, Resources, Input 등의 정보를 README.md 또는 
별도의 wiki 에 작성하여 관리해야 한다. terraform-docs 는 이러한 점에 있어서 개발자가 일일이 README.md 파일을 업데이트하는 불편함을 해결해준다. 

terraform-docs cli, git-commit-hook 등을 사용할 수 있으며, 현재 출시된 [github-action](https://github.com/terraform-docs/gh-actions) 도 존재하기 때문에 CI/CD 에 포함할 수 도 있다. 
