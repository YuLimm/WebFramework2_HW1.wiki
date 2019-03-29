**[설명]**

Product 조회 페이지인 product.jsp 에 제품 상세 페이지인 viewProduct.jsp 로 이동하는 버튼을 구현한 코드를 추가했고, 선택한 제품의 id를 url 매개변수로 넘겨주었다. ProductController 의 viewProduct 함수에서 productService 객체를 이용해 제품의 id에 맞는 Product 모델을 넘겨받고, viewProduct.jsp 페이지로 이동하도록 처리했다. viewProduct.jsp 에서는 BootStrap의 Grid 시스템을 사용해서 "product"라는 이름으로 저장한 Product 모델의 정보(image, product name, category, price, manufacturer, description)를 나타냈다.

**[수행결과 스크린샷]**

![products jsp](https://user-images.githubusercontent.com/35207426/55215973-d1092c00-523e-11e9-862a-b8b803c38638.PNG)

![viewProduct jsp](https://user-images.githubusercontent.com/35207426/55215989-dd8d8480-523e-11e9-9e2f-1f885370c834.PNG)