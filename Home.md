Welcome to the WebFrameWorkHelloProductDB wiki!

Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡
쳐해서 보여라.
![](https://github.com/seokjune96/WebFrameWorkHelloProductDB/blob/master/src/main/resources/actuator.PNG)

/actuator/mappgins 한 결과 입니다.

# POSTMAN 응답 캡쳐화면

상품 생성
## POST http://localhost:9090/api/v1/products
![](https://github.com/seokjune96/WebFrameWorkHelloProductDB/blob/master/src/main/resources/createproduct.PNG)

상품 전체 조회
##  Get http://localhost: 9090/api/v1/products
![](https://github.com/seokjune96/WebFrameWorkHelloProductDB/blob/master/src/main/resources/allproducts.PNG)

상품 id로 조회
## Get  http://localhost:9090/api/v1/products/3
![](https://github.com/seokjune96/WebFrameWorkHelloProductDB/blob/master/src/main/resources/findidproduct.PNG)

카테고리로 조회
## http://localhost:9090/api/v1/products/category/IT
![](https://github.com/seokjune96/WebFrameWorkHelloProductDB/blob/master/src/main/resources/findcategory.PNG)

상품 수정
## PUT http://localhost: 9090/api/v1/products/2
![](https://github.com/seokjune96/WebFrameWorkHelloProductDB/blob/master/src/main/resources/updateproduct.PNG)

상품 삭제
## DELETE http://localhost:9090/api/v1/products/3
![](https://github.com/seokjune96/WebFrameWorkHelloProductDB/blob/master/src/main/resources/delete.PNG)