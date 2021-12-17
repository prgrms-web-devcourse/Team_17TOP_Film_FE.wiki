# 🧨설정 방법
1. AWS에서 `CloudFront 페이지로 접속` 합니다.
2. `배포 생성(Create Distribution)을 선택` 합니다.
3. **원본**에서 **원본 도메인**에 대해 드롭다운 목록에서 `S3 버킷의 REST API 엔드포인트를 선택`합니다. 또는 `S3 버킷의 웹 사이트 엔드포인트를 입력`합니다. 
4. **기본 캐시 동작, 뷰어**에서 **뷰어 프로토콜 정책**에 대해` HTTP 및 HTTPS 또는 HTTP를 HTTPS로 리디렉션을 선택`합니다.
참고: HTTPS Only(HTTPS만)를 선택하면 모든 HTTP 요청이 차단됩니다.
5. **기본값 루트 객체에** `루트가 될 파일(ex: index.html)을 입력`합니다.
6. CloudFront에서 사용자 지정 도메인을 사용하지 않는 경우, 배포 생성(Create Distribution)을 선택하여 프로세스를 완료합니다. 
- 사용자 지정 도메인을 사용하는 경우, 참고한 링크를 확인 하세요!
## SPA의 경우
라우팅 처리 시 403, 404를 만나지 않으려면`S3와 CloudFornt에 설정이 필요`합니다.
### 1. S3 설정하기
 - S3의 정적 웹사이트 호스팅에서 인덱스 문서와 오류 문서를 모두 index.html로 설정합니다.
### 2. CloudFront 설정하기
 - 오류 페이지 에서 403과 404 케이스를 200 OK로 수정하도록 설정합니다.
 - Response Page Path에 /index.html을 입력 해줍니다.


+ 무효화...는 일회용이다... 할 때마다 새로 생성해줘야합니다

## 참고한 링크

https://leonkong.cc/posts/til-react-router-s3-cloudfront.html
https://aws.amazon.com/ko/premiumsupport/knowledge-center/cloudfront-https-requests-s3/