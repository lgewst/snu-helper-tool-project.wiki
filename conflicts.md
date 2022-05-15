## API
> [GET /conflicts/{conflict_id}/later/](https://github.com/lgewst/snu-helper-tool-project/wiki/conflicts/#later-update) later update

## later update

target_version 이후의 변경사항을 response

- **URL**

  /conflicts/{conflict_id}/later/

- **Method**

  `GET`

- **URL Params**

  **필수**  
  `later_version`: 변경사항을 알고싶은 이후 버전 (ex. `94.0.4606.0`)  

- **Data Params**
  
  NONE

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "conflict_id": string,
        "functions": [
          {
            "name": string,
            "target_version_code": [
              {
                "line": int,
                "content": string,  // "\n"은 뺌
              },
              ...
            ],
            "later_version_code": [
              {
                "line": int,
                "content": string,  // "\n"은 뺌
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
            ],
            "summary": {
              // to be added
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
- **Sample Call**:
- **Notes**: 


