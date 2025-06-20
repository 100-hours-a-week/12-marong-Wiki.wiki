## 📍 배경
- 로컬에서는 잘 돌아가던 코드가 인스턴스에 올리려니까 에러 발생

## 📍 에러내용
<details>
<summary>에러로그 확인</summary>

```
INFO:     127.0.0.1:37870 - "POST /api/v2/tenants/default_tenant/databases/default_database/collections/bfbda449-9c7b-4871-ab13-9990b4500b37/get HTTP/1.1" 500 Internal Server Error
Traceback (most recent call last):
File "/home/kkolbuyw/.local/lib/python3.10/site-packages/chromadb/api/base_http_client.py", line 99, in _raise_chroma_error
    resp.raise_for_status()
  File "/home/kkolbuyw/.local/lib/python3.10/site-packages/httpx/_models.py", line 829, in raise_for_status
    raise HTTPStatusError(message, request=request, response=self)
httpx.HTTPStatusError: Server error '500 Internal Server Error' for url '

http://localhost:8001/api/v2/tenants/default_tenant/databases/default_database/collections/bfbda449-9c7b-4871-ab13-9990b4500b37/get

'
For more information check:

https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/home/kkolbuyw/12-marong-AI-post/chroma_check.py", line 19, in <module>
    print(latest_mbti.peek(limit=5))
  File "/home/kkolbuyw/.local/lib/python3.10/site-packages/chromadb/api/models/Collection.py", line 156, in peek
    self._client._peek(
  File "/home/kkolbuyw/.local/lib/python3.10/site-packages/chromadb/telemetry/opentelemetry/

init

.py", line 150, in wrapper
    return f(

*args, **kwargs)
  File "/home/kkolbuyw/.local/lib/python3.10/site-packages/chromadb/api/fastapi.py", line 391, in _peek
    self._get(
  File "/home/kkolbuyw/.local/lib/python3.10/site-packages/chromadb/telemetry/opentelemetry/init.py", line 150, in wrapper
    return f(*

args, **kwargs)
  File "/home/kkolbuyw/.local/lib/python3.10/site-packages/chromadb/api/fastapi.py", line 417, in _get
    resp_json = self._make_request(
  File "/home/kkolbuyw/.local/lib/python3.10/site-packages/chromadb/api/fastapi.py", line 106, in _make_request
    BaseHTTPClient._raise_chroma_error(response)
 File "/home/kkolbuyw/.local/lib/python3.10/site-packages/chromadb/api/base_http_client.py", line 103, in _raise_chroma_error
    raise Exception(f"{resp.text} (trace ID: {trace_id})")
Exception: {"error":"AttributeError("'list' object has no attribute 'tolist'")"} (trace ID: 0)
```
</details>

- ChromaDB 서버 내부에서 데이터를 JSON으로 직렬화하는 과정에서 `tolist()` 메서드를 호출하려다가 발생한 문제
- ChromaDB의 서버 코드에서는 대개 `numpy.ndarray` 타입의 배열에 `.tolist()`를 사용해 리스트로 변환하도록 짜여 있는데, 여기에 일반 Python `list` 객체를 전달하면 `list`에는 `tolist()` 메서드가 없어서 `AttributeError(”’list’ object has no attribute ‘tolist’”)` 가 발생하는 것


## 📍 해결
### ✔️ 기존코드
`holder_vec = [0.0], dtype=float`
```
# user 히스토리 기록
            self.user_history_col.add(
                ids=[str(uuid.uuid4())],
                metadatas=[common_meta],
                documents=[""],
            )
```

### ✔️ 해결방안
`holder_vec = np.array([0.0], dtype=float)`
- `np.array` 지정

```
# user 히스토리 기록
            self.user_history_col.add(
                ids=[str(uuid.uuid4())],
                metadatas=[common_meta],
                documents=[""],
                embeddings=[holder_vec] # 추가
            )
```
- `holder_vec` 임베딩
