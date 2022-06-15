## API
> [GET /chromium/init/](https://github.com/lgewst/snu-helper-tool-project/wiki/chromium/#initialize) chromium repo, webosose repo, version 초기 설정  
> [GET /chromium/dir/](https://github.com/lgewst/snu-helper-tool-project/wiki/chromium/#directory-list) directory list  
> [GET /chromium/file/](https://github.com/lgewst/snu-helper-tool-project/wiki/chromium/#file) file  
> [GET /chromium/blame/](https://github.com/lgewst/snu-helper-tool-project/wiki/chromium/#blame) blame  
> [GET /chromium/conflict/{conflict_id}/related/](https://github.com/lgewst/snu-helper-tool-project/wiki/chromium/#related-commit) related commit  
> [GET /chromium/author/](https://github.com/lgewst/snu-helper-tool-project/wiki/chromium/#author-url) author url  

## initialize
- **URL**

  /chromium/init/

- **Method**

  `GET`

- **URL Params**

  **Required**:

  `chromium_repo`: chromium repo path (ex. `/home/seunghan/chromium/src`)  
  `webosose_repo`: webosose repo path (ex. `/home/seunghan/chromium91`)  
  `current_version`: current version (ex. `91.0.4472.0`)  
  `target_version`: target version (ex. `92.0.4515.0`)  
  `webos_patch_id`: webos patch id (ex. `7cef9376f8f6f59d7dc8f572716c1aaf28b3d9b2`)

- **Data Params**
  
  NONE

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {"message": "initialized!"}
      ```
- **Error Response**   
    - Invalid chromium repo  
      **Code:** 400   
      **Content**
      ```
      {
        "error_code": 10001,
        "message": "Invalid chromium repo"
      }
      ```
    - Invalid webosose repo  
      **Code:** 400   
      **Content**
      ```
      {
        "error_code": 10002,
        "message": "Invalid webosose repo"
      }
      ```
    - Invalid version  
      **Code:** 400   
      **Content**
      ```
      {
        "error_code": 10003,
        "message": "Invalid version"
      }
      ```
- **Sample Call**:
- **Notes**: 


## directory list  
- **URL**

  /chromium/dir/

- **Method**

  `GET`

- **URL Params**

  `path`: target directory path (chromium/src 기준 상대경로)  
    - path가 주어지지 않으면 자동으로 `./`랑 같다고 간주함

- **Data Params**
  
  NONE

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "directories": [
          {
            "name": string,
            "path": string
          },
          ...
        ],
        "files": [
          {
            "name": string,  
            "path": string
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
    - Invalid path (path가 없거나)  
      **Code:** 400   
      **Content**
      ```
      {
        "error_code": 10004,
        "message": "Invalid path"
      }
      ```
- **Sample Call**:
- **Notes**: 
    - "directories"에 `../`도 담겨있다. (root가 아닌경우)


## file  
- **URL**

  /chromium/file/

- **Method**

  `GET`

- **URL Params**

  **필수**  
  `path`: target file path (chromium/src 기준 상대경로)  

- **Data Params**
  
  NONE

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "conflicts": [
          {
            "id": string,
            "code": [
              {
                "line": int,
                "content": string,  // "\n"은 뺌
                "function": string,
              }, ...
            ]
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
    - Invalid path (path가 없거나)  
      **Code:** 400   
      **Content**
      ```
      {
        "error_code": 10004,
        "message": "Invalid path"
      }
      ```
- **Sample Call**:
- **Notes**: 

## blame  
- **URL**

  /chromium/blame/

- **Method**

  `GET`

- **URL Params**

  **필수**  
  `path`: target file path (chromium/src 기준 상대경로)  

- **Data Params**
  
  NONE

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "conflicts": [
          {
            "id": string,
            "blame": [
              {
                "commit_id": string,
                "commit_url": string,  
                "review_url": string,  // 없으면 ""
                "author_url": string,  
                "line_start": int,
                "line_end": int,
                "author_name": string,
                "author_email": string,
                "date": string  // format XXXX-XX-XX XX:XX:XX (ex. "2021-01-27 01:32:55")
                "commit_msg": {
                      "detail":string,
                      "release":string,
                }
              }, ...
            ]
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
    - Invalid path (path가 없거나)  
      **Code:** 400   
      **Content**
      ```
      {
        "error_code": 10004,
        "message": "Invalid path"
      }
      ```
- **Sample Call**:
- **Notes**: 


## related commit  
- **URL**

  /chromium/conflict/{id}/related

- **Method**

  `GET`

- **URL Params**

  **필수**  
  `line_num`: target file's line number  
  `commit_num`: related commit numbers

- **Data Params**
  
  NONE

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "commit_urls": string,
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

  /chromium/author/

- **Method**

  `GET`

- **URL Params**

  **필수**    
  `commit_id`: commit id  
  `author_email`: author url  

- **Data Params**
  
  NONE

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "commit_id": string,
        "author_urls": string,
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

