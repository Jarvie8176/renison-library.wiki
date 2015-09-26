Welcome to the renison-library wiki!

# API

```
/webapp/api/v1
```

## GET

+ /webapp/api/v1/book/ get content of all books as a collection of single search results

 Example:

```
GET /webapp/api/v1/book/
```

RESPONSE
          
```json
[
  {
    "content": {
      "ISBN": "9787100021111",
      "Dewey": "901 G40",
      "Author": "Ge \u845b\u6653\u97f3 Xiaoyin"
    },
    "cover": "image/cover/s5845929.jpg",
    "title": "Chinese cultural knowledge collection: Historical Scenic Sites in China, Zhongguo de Mingsheng Guji \u4e2d\u56fd\u81ea\u7136\u5730\u7406\u77e5\u8bc6\u4e1b\u4e66\uff1a\u4e2d\u56fd\u7684\u540d\u80dc\u53e4\u8ff9"
  },
  
  ...
  
  {
    "content": {
      "ISBN": "9787105029525",
      "Dewey": "951.5 W46",
      "Author": "Wang  \u738b\u8d35 Gui"
    },
    "cover": "image/cover/default-book-cover.jpg",
    "title": "Comments on the Historical Status of Tibet, \u897f\u85cf\u5386\u53f2\u5730\u4f4d\u8fa8"
  }
]
```

+ /webapp/api/v1/book/search?field={searchable_field}&keyword={keyword}
+ searchable_field can be: title, author, isbn
+ keyword can be any text

  returns book contents that matches the searching criteria

  Example:

```
GET /webapp/api/v1/book/search?title=historical+tibet
```

RESPONSE
          
```json

{
    "books": [
        {
            "content": {
                "ISBN": "9787105029525",
                "Dewey": "951.5 W46",
                "Author": "Wang  王贵 Gui"
            },
            "cover": "image/cover/default-book-cover.jpg",
            "title": "Comments on the Historical Status of Tibet, 西藏历史地位辨"
        }
    ]
}

```

```
GET /webapp/api/v1/book/search/?field=title&keyword=historical
```

RESPONSE
          
```json

{
    "books": [
        {
            "content": {
                "ISBN": "9787100021111",
                "Dewey": "901 G40",
                "Author": "Ge 葛晓音 Xiaoyin"
            },
            "cover": "image/cover/s5845929.jpg",
            "title": "Chinese cultural knowledge collection: Historical Scenic Sites in China, Zhongguo de Mingsheng Guji 中国自然地理知识丛书：中国的名胜古迹"
        },
        {
            "content": {
                "ISBN": "9787105029525",
                "Dewey": "951.5 W46",
                "Author": "Wang  王贵 Gui"
            },
            "cover": "image/cover/default-book-cover.jpg",
            "title": "Comments on the Historical Status of Tibet, 西藏历史地位辨"
        }
    ]
}

```