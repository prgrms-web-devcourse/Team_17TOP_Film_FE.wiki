# 🧨설정 방법
1. AWS에서 `CloudFront 페이지로 접속` 합니다.
2. `배포 생성(Create Distribution)을 선택` 합니다.
3. **원본**에서 **원본 도메인**에 대해 드롭다운 목록에서 `S3 버킷의 REST API 엔드포인트를 선택`합니다. 또는 `S3 버킷의 웹 사이트 엔드포인트를 입력`합니다. 
4. **기본 캐시 동작, 뷰어**에서 **뷰어 프로토콜 정책**에 대해` HTTP 및 HTTPS 또는 HTTP를 HTTPS로 리디렉션을 선택`합니다.
참고: HTTPS Only(HTTPS만)를 선택하면 모든 HTTP 요청이 차단됩니다.
5. **기본값 루트 객체에** `루트가 될 파일(ex: index.html)을 입력`합니다.
6. CloudFront에서 사용자 지정 도메인을 사용하지 않는 경우, 배포 생성(Create Distribution)을 선택하여 프로세스를 완료합니다. 
- 사용자 지정 도메인을 사용하는 경우, 참고한 링크를 확인 하세요!

참고한 링크
https://aws.amazon.com/ko/premiumsupport/knowledge-center/cloudfront-https-requests-s3/