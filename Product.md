요청 방법    | 기능         |  요청 주소                   
-----------|-------------|------------------------|
GET        | 인덱스에서 페이지상품 보여주기  | /?page=  |
GET        | 상품 상세보기  | /products/{productId} |
GET        | 카테고리 별 상품보기  | /categories/{categoryId}/products?page= |
GET        | 카테고리 별 브랜드 상품보기  | /categories/{categoryId}/brands/{brandId}/products?page= |
GET        | 상품명/브랜드(action) 별 검색 결과 보기 | /search/{action}?params= |