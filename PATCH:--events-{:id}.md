## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `PATCH` |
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
    "id": 2,
    "title": "일정 제목",
    "description": "일정 내용",
    "author": "작성자 이름",
    "date": "20260401"
}
```


#### Error


| Status | Status Detail | 설명 |
| :--- | :--- | :--- |
| `403` | Forbidden | 비밀번호 오류 |
| `404`| Not Found | 존재하지 않는 일정 아이디 |

-- END OF DOCUMENTATION --
