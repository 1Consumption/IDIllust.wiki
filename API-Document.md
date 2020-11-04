## Base URL : http://3.34.77.7

### Entry (첫 화면)
### GET `http://3.34.77.7/api/entry`
#
### Category (카테고리 종류들)
### GET `http://3.34.77.7/api/categories`
## Response EX)
- highlighting_url 추가
```
{
  "categories": [
    {
      "id": 1,
      "name": "skin",
      "url": "https://codesquad-mocha.s3.ap-northeast-2.amazonaws.com/IDIllust/ic/ic_category/ic_category_10_skin.png",
      "highlighting_url": "https://codesquad-mocha.s3.ap-northeast-2.amazonaws.com/IDIllust/ic/ic_category_black/ic_category_10_skin.png"
    }
}
```
#
### Component (컴포넌트 종류들)
### GET `http://3.34.77.7/api/categories/{categoryId}/components`
#
### Component (컴포넌트 default 요청)
### GET `http://3.34.77.7/api/categories/{categoryId}/components/{componentId}`
#### Ex) hair의 color가 갈색, 노랑, 검정 순일 때, default로 첫 번째 갈색을 내려줌
#
### ThumbUrl (미리보기 화면에 필요한 요청)
### GET `http://3.34.77.7/api/categories/{categoryId}/components/{componentId}/colors/{colorId}`
#