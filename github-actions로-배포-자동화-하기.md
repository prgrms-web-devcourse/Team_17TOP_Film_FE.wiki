## github actions를 사용해서 main 브랜치로 push 할 경우 aws s3에 자동 배포 되도록 설정~

처음에는 pr이 머지될 때, main으로 직접 push 할 경우를 지정하고 싶었는데 actions가 두번 도는 현상이 발생했다.
결국 pr이 머지가 될 때 push가 발생하기 때문에 push로만 지정해줘도 괜찮았다!