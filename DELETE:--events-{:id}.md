## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `DELETE` |
| **Endpoint** | `/events/{:id}` |

- 일정 삭제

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
        "password": "password"
    }, 
```
## 3. Response
#### Success<br />Status Code: `204 No Content`

### 🔹 Headers

| Key | Value | 설명 |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | 데이터 타입 |

### 🔹 Response Body
바디 없음

#### Error


| Status | Status Detail | 설명 |
| :--- | :--- | :--- |
| `403` | Forbidden | 비밀번호 오류 |
| `404`| Not Found | 존재하지 않는 일정 아이디 |

-- END OF DOCUMENTATION --
