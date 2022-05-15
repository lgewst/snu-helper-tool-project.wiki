## API
> [GET /diff/dir/](https://github.com/lgewst/snu-helper-tool-project/wiki/Diff/#version-scale) 버전 규모 directory list  

## version scale   
- **URL**

  /diff/dir/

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
        "total_insertion": int,
        "total_deletion": int,
        "current_version": string,
        "target_version": string,
        "directories": [
          {
            "name": string,
            "path": string,
            "insertion": int,
            "deletion": int
          },
          ...
        ],
        "files": [
          {
            "name": string,  
            "path": string,
            "insertion": int,
            "deletion": int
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
