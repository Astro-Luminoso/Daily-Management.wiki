## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `PUT` |
| **Endpoint** | `/events/{:id}` |

- 일정의 제목과 작성자 정보 변경

---

## 2. Request

### 🔹 Headers
| Key | Value | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `Content-Type` | `application/json` | ✅ | 데이터 타입 |

### 🔹 Path / Query Parameters

1. PathVariable

| 항목 | 내용 |
| :--- | :--- | 
| **id** | 일정 아이디 |


### 🔹 Request Body
```json
    {
        "title": "Event Title", 
        "author": "Name of Author", 
        "password": "password"
    }, 
```
## 3. Response
#### Success<br />Status Code: `200 OK`

### 🔹 Headers

| Key | Value | 설명 |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | 데이터 타입 |

### 🔹 Response Body
```json
{
    "title": "Event Title", 
    "description": "Event Description", 
    "author": "Name of Author", 
}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `403` | Forbidden | 비밀번호 오류 |
| `404`| Bad Request | 존재하지 않는 일정 아이디 |

-- END OF DOCUMENTATION --
