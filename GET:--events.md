## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `GET` |
| **Endpoint** | `/events` |

---

## 2. Request

### 🔹 Headers
| Key | Value | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `Content-Type` | `application/json` | ✅ | 데이터 타입 |

### 🔹 Path / Query Parameters

요구사항 없음

### 🔹 Request Body

요구사항 없음

## 3. Response
#### Success<br />Status Code: `200 OK`

### 🔹 Headers
| Key | Value | 설명 |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | 데이터 타입 |

### 🔹 Response Body

#### 1. DB 테이블에 데이터가 없는 경우 혹은 존재하지 않는 작성자를 쿼리로 받은 경우
```json
{
    "eventList": [] 
}
```
##### 2. Else
```json
{
    "eventList": [
        {
            "id": 1,
            "title": "Event Title", 
            "description": "Event Description", 
            "author": "Name of Author", 
            "date": "20260401",
        }, 
    ]
}
```

#### Error
해당 요청에 대한 클라이언트 에러는 없음.

-- END OF DOCUMENTATION --




