# 🅺 Kotlin Convention

## 1️⃣ File(Class, Interface)

- **PascalCase**, 명사 또는 명사구로 시작
    
    ```kotlin
    // Travel.kt             // TravelActivity.kt            // VisitFragment.kt
    class Travel { ... }     class TravelActivity { ... }    class VisitFragment { ... }
    ```

    > ### 📂 data
    - **Dto**
      - `ResponseBody에 사용될 때` : data 이름 + Response

        ```kotlin
        data class TravelResponse(...)
        ```

      - `RequestBody에 사용될 때` : data 이름 + Request
    
        ```kotlin
        data class TravelRequest(...)
        ```

      - `그 외` : data 이름 + dto

        ```kotlin
        data class TravelVisitDto(...)
        ```

    - **Client**
      - 서비스명 + Client

        ```kotlin
        object StaccatoClient { ... }
        ```

    - **ApiService**
      - 카테고리명 + ApiService

        ```kotlin 
        interface TravelApiService { ... }
        ```

    - **DataSource**
      - `interface` : 카테고리명 + DataSource

        ```kotlin
        interface TravelRemoteDataSource { ... }
        ```

      - `implementation` : 카테고리명 + source 타입 + DataSource

        ```kotlin
        class TravelRemoteDataSource() { ... }
        ```

    - **Repository**
      - `interface` : 카테고리명 + Repository

        ```kotlin
        interface TravelRepository { ... }
        ```

      - `implementation` : 카테고리명 + Default + Repository

        ```kotlin
        class TravelDefaultRepository() { ... }
        ```



    > ### 📂 presentation
    - **Handler**
      - 화면명 + Handler

        ```kotlin
        // ex) TravelFragment.kt에 사용되는 Handler
        interface TravelHandler { ... }
        ```

    - **UiModel**
      - 화면명 + UiModel

        ```kotlin
        // ex) TravelFragment.kt에 사용되는 UiModel
        data class TravelUiModel(...)
        ```

    - **ViewModel**
      - 화면명 + ViewModel

        ```kotlin
        data class TravelViewModel(...)
        ```

    > ### common
    - **Mapper**
        - 카테고리명 + Mapper

          ```kotlin
          data class TravelMapper(...)
          ```

<br>

## 2️⃣ Function

- **camelCase**, 동사 또는 동사구로 시작, 요약이 아닌 풀네임으로 작성
    
    > ### 함수 순서
    - `override`
    - `public`
    - `private`
      - 공용 private 함수를 맨 아래에 위치
    - `companion object`

    > ### ApiService
    - **@GET** 

      ```kotlin
      fun getXXX(...)
      ```
    - **@POST**

      ```kotlin
      fun postXXX(...)
      ```    
    - **@DELETE**

      ```kotlin
      fun deleteXXX(...)
      ```
    - **@PUT**

      ```kotlin
      fun putXXX(...)
      ```    

    > ### DataSource, Repository
      
    - **@GET**
      - 단수
        ```kotlin
        fun getXXX(...)
        ```
      - 복수
        ```kotlin
        // 조건을 걸어 일부만 가져올 때
        fun getXXXs(...)

        // 전부 가져올 때
        fun getAllXXXs(...)
        ```

    - **@POST**

      ```kotlin
      fun addXXX(...) or fun createXXX(...) 
      ```    

    - **@DELETE**

      ```kotlin
      fun deleteXXX(...)
      ```

    - **@PUT**

      ```kotlin
      fun updateXXX(...)
      ``` 

    > ### ViewModel
    - **서버에서 데이터를 불러올 때**

        ```kotlin
        fun fetchXXX(...)
        ``` 
<br>

## 3️⃣ Variable

- **camelCase**, 명사 또는 명사구로 시작, 요약이 아닌 풀네임으로 작성
    
  ```kotlin
  val userName = "user"
  ```
    
<br>

## 4️⃣ Constant
- **UPPER_SNAKE_CASE**(모두 대문자), 밑줄로 단어 구분, scalar 값은 const 변경자 사용

  ```kotlin
  const val NUMBER = 5
  val NAMES = listOf("Alice", "Bob")
  val EMPTY_ARRAY = arrayOf()
  ```

<br>


# 🆇 XML Convention

## xml IDs <What>

**CamelCase의 대문자를 축약**한 형태
단, 축약해서 한 글자라면 풀네임 작성
 ex) TextView → `tv` , Space → `space` 

View | 축약형
-- | --
TextView | tv_
ImageView | iv_
CheckBox | cb_
RecyclerView | rv_
EditText | et_
ProgressBar | pb_
FrameLayout | frame_
TableLayout | table_
TabLayout | tab_
NestedScrollView | nsv_
Space | space_
Switch | switch_
AbcDeFgh | adf_
Abcdef | abcdef_
MyCustomView | my_custom_view
YourView | your_view
Button | btn_

**예외**

- View의 이름에 Material, AppCompat이 있다면 이는 생략
  - ex) MaterialToolbar → `toolbar`
- View의 이름이 Toolbar, Divider 와 같이 1개의 대문자만 존재한다면 풀네임 작성
단, Button은 btn으로 작성
  - ex) Divider → `divider` , Button → `btn`
- Layout View의 경우 Layout 글자는 생략하고 종류 이름만 작성
  - ex) FrameLayout → `frame`

<br>

## Resource Naming

<img width="456" alt="image" src="https://github.com/user-attachments/assets/09ae4abb-6adf-436b-915f-4a63bb14d112">  

<br>
<br>

<img width="621" alt="image" src="https://github.com/user-attachments/assets/aa1df33c-a18e-4eed-9ea1-cb04302dd8b4">

<br>
<br>

<img width="1148" alt="image" src="https://github.com/user-attachments/assets/d1477e1e-fa89-460d-8883-ca7a48709561">

