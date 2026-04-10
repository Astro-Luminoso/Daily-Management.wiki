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

No Path / Query parameters Required.

### 🔹 Request Body

No Request Body Required

## 3. Response
#### Success<br />Status Code: `200 OK`

### 🔹 Headers
| Key | Value | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `Content-Type` | `application/json` | ✅ | 데이터 타입 |

### 🔹 Response Body

#### 1. No Tuples in Entity
```json
[] 
```
##### 2. Else
```json
[
    {
        "id": 1,
        "title": "Event Title", 
        "description": "Event Description", 
        "author": "Name of Author", 
        "date": "20260401",
    }
]
```

#### Error
API Will not response any client errors for this request.







-- END OF DOCUMENTATION --




