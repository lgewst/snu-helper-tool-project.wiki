## API
> [GET /functions/later/](https://github.com/lgewst/snu-helper-tool-project/wiki/functions/#later-update) later update  
> [GET /functions/diff/](https://github.com/lgewst/snu-helper-tool-project/wiki/functions/#comparison-of-two-version-function) comparison of two version function

## later update

target_version 이후의 변경사항

- **URL**

  /functions/later/

- **Method**

  `GET`

- **URL Params**

  **필수**  
  `path`: chromium file path  
  `later_version`: 변경사항을 알고싶은 이후 버전 (ex. `94.0.4606.0`)  
  `func`: function name  

- **Data Params**
  
  NONE

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "name": string  // function name
        "path": string  // file path
        "target_version": string
        "later_version": string
        "left_id": string
        "right_id": string
        "target_version_code": [
          {
            "index": int,
            "line": int,
            "content": string,  // "\n"은 뺌
            "type": string  // {"none", "deleted", "no change"} 중 하나
          },
          ...
        ],
        "later_version_code": [
          {
            "index": int,
            "line": int,
            "content": string,  // "\n"은 뺌
            "type": string  // {"none", "inserted", "no change"} 중 하나
          },
          ...
        ],
        "logs": [  // 최근 것 먼저
          {
            "commit_id": string,
            "commit_url": string,  
            "review_url": string,  
            "author_url": string,  
            "author_name": string,
            "author_email": string,
            "date": string,  // format XXXX-XX-XX XX:XX:XX (ex. "2021-01-27 01:32:55")
            "commit_msg": {
              "detail":string,
              "release":string,
            }
          },
          ...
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
    - 해당 버전이 존재하지 않음  
      **Code:** 400   
      **Content**
      ```
      {
        "message": "Invalid version '{version}'"
      }
      ```
    - 해당 버전의 path가 없음  
      **Code:** 400   
      **Content**
      ```
      {
        "message": "Path '{path}' dose not exist in '{version}'"
      }
      ```
    - webos에서 만들어진 함수인 경우 or 함수를 찾지 못함  
      **Code:** 400   
      **Content**
      ```
      {
        "message": "function '{fname}': no match" 
      }
      ```
- **Sample Call**:
- **Notes**: 

## comparison of two version function

target_version 이후의 변경사항

- **URL**

  /functions/diff/

- **Method**

  `GET`

- **URL Params**

  **필수**  
  `path`: chromium file path  
  `func`: function name  
  `left_id`: 왼쪽에 보여줄 커밋 id  
  `right_id`: 오른쪽에 보여줄 커밋 id  

- **Data Params**
  
  NONE

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "name": string  // function name
        "path": string  // file path
        "left_id": string
        "right_id": string
        "left_code": [
          {
            "index": int,
            "line": int,
            "content": string,  // "\n"은 뺌
            "type": string  // {"none", "deleted", "no change"} 중 하나
          },
          ...
        ],
        "right_code": [
          {
            "index": int,
            "line": int,
            "content": string,  // "\n"은 뺌
            "type": string  // {"none", "inserted", "no change"} 중 하나
          },
          ...
        ]
      }
      ```
- **Error Response**   
- **Sample Call**:
- **Notes**: 


