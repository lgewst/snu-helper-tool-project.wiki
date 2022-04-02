## API
> [GET /chromium/init/](https://github.com/lgewst/snu-helper-tool-project/wiki/API/#initialize) chromium repo, webosose repo, version 초기 설정  
> [GET /chromium/dir](https://github.com/lgewst/snu-helper-tool-project/wiki/API/#directory-list) directory list  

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
      {"message": "Invalid chromium repo"}
      ```
    - Invalid webosose repo  
      **Code:** 400   
      **Content**
      ```
      {"message": "Invalid webosose repo"}
      ```
    - Invalid version  
      **Code:** 400   
      **Content**
      ```
      {"message": "Invalid version"}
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
      {"message": "Initialize repositories and version first!"}
      ```
    - Invalid path (path가 없거나)  
      **Code:** 400   
      **Content**
      ```
      {"message": "Invalid path"}
      ```
- **Sample Call**:
- **Notes**: 
    - "directories"에 `../`도 담겨있다. (root가 아닌경우)

