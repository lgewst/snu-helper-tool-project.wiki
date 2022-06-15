## API
> [GET /author/related/](https://github.com/lgewst/snu-helper-tool-project/wiki/author/#related-commit) related commit  
> [GET /author/url/](https://github.com/lgewst/snu-helper-tool-project/wiki/author/#author-url) author url  

## related commit  
- **URL**

  /author/related/

- **Method**

  `GET`

- **URL Params**

  **필수**    
  `commit_id`: commit id  
  `author_email`: author email  

- **Data Params**
  
  NONE

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "commit_id": string,
        "author_email": string,
        "commits": [
          "index": int  // 1부터 시작, 관련도가 높은 것 먼저
          "id": string  // related commit id
          "commit_url": string  // related commit url
          "relevance": double  // 관련도 0 ~ 1.0 사이의 값
        ]
      }
      ```
- **Error Response**   
    - Uninitialized  
      **Code:** 400   
      **Content**
      ```
      {
        "error_code": 10000,
        "message": "Initialize repositories and version first!"
      }
      ```
- **Sample Call**:
- **Notes**: 


## author url  
- **URL**

  /author/url/

- **Method**

  `GET`

- **URL Params**

  **필수**    
  `commit_id`: commit id  
  `author_email`: author email  

- **Data Params**
  
  NONE

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "commit_id": string,
        "author_email": string,
        "author_url": string,
      }
      ```
- **Error Response**   
    - Uninitialized  
      **Code:** 400   
      **Content**
      ```
      {
        "error_code": 10000,
        "message": "Initialize repositories and version first!"
      }
      ```
- **Sample Call**:
- **Notes**: 

