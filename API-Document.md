## Base URL : http://3.34.77.7

### Entry (첫 화면)
### GET `http://3.34.77.7/api/entry`
#
### Category (카테고리 종류들)
### GET `http://3.34.77.7/api/categories`
#
### Component (컴포넌트 종류들)
### GET `http://3.34.77.7/api/categories/{categoryId}/components`
#
### Component (컴포넌트 default 요청)
### GET `http://3.34.77.7/api/categories/{categoryId}/components/{componentId}`
#### Ex) hair의 color가 갈색, 노랑, 검정 순일 때, default로 첫 번째 갈색을 내려줌
#
### Color (컴포넌트의 색 종류들)
### GET `http://3.34.77.7/api/categories/{categoryId}/components/{componentId}/colors`
#
### ThumbUrl (미리보기 화면에 필요한 요청)
### GET `http://3.34.77.7/api/categories/{categoryId}/components/{componentId}/colors/{colorId}`
#