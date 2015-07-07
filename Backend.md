## 백엔드 구조
* 지향하는 구조는 Stateless Server를 지향한다.

Web Server - WAS - DB

* 사용자 이미지는 AWS의 S3에 업로드를 한다. 
* 사용자 업로드 / URL -> EC2 -> S3로 구현  