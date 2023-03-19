## 1. 의도치 않은 비교?
![image](https://user-images.githubusercontent.com/97277365/226172485-5c1f43cc-e084-4998-b324-d93b2a0cfd95.png)

```javascript
const allData = await Post.find({ postType, show: true }).sort("createdAt");
const idx = allData.findIndex((element) => JSON.stringify(element._id) === _id);
```
=> stringfy를 사용하여 문자열로 바꾼다음 비교하면 해결!