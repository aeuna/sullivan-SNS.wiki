
### 1. pages/api 폴더 아래 api 스크립트 파일을 만든다.
![image](https://user-images.githubusercontent.com/67747870/120661051-e3d4b680-c4c2-11eb-981f-7cbe4a9a12c5.png)
- 위와 같은 폴더구조를 만들 경우 api 주소는 'http://localhost:3000/api/posts'

### 2. api 작성 방법
```
export default function getPosts(req, res) => {
  /* 데이터베이스에서 데이터 가져와서 리턴 */
  res.status(200).json(posts);
};
```
```
export default function handler(req, res) {
  if (req.method === 'POST') {
    // 요청 받은 메소드가 POST 라면 요청 바디에서 업데이트할 데이터 파싱해오기
    const updateData = req.body.updateData;
    // 데이터베이스에 updateData 들고가서 업데이트 하고오기
  }
  res.status(200).json({message: '업데이트 성공'});
}
```
- 함수를 작성한다.
- 파라미터로 요청객체와 응답객체를 받는다.
- 요청객체의 메소드에 따라 함수가 해야할 일을 구현한다.
- 일 처리가 끝나면 응답객체를 통해 처리상태 코드와 json 형식의 데이터를 리턴한다.

### 3. api 사용하기
```
async function handler() {
  const response = await fetch('/api/posts'[, options]);
  const data = await response.json();
  await setState(data);
}
```
- url에 도메인 주소(localhost:3000)을 붙일 필요 없다.
- 응답받은 데이터로 상태를 업데이트한다.

```
fetch(`/api/posts/${postId}`);
```
- 디테일 데이터를 위한 동적 라우팅