## 1. populate로 가져온 데이터의 타입을 인지 못하는 경우
![image](https://user-images.githubusercontent.com/97277365/225911351-b6e78b80-6753-44c4-ad1e-37d41d6a8a16.png)
![image](https://user-images.githubusercontent.com/97277365/225911406-c183c152-33ff-4112-890b-d5f0816679f8.png)

<br>

타입스크립트가 오류를 내던 곳은 총 3부분이었다.  
처음 populate시에 새로 참조하여 붙여지는 속성의 타입,  
그래서 받아온 데이터의 존재 유무,  
그리고 데이터를 reduce로 실행할 때 각각의 데이터 조각속의 속성 타입과 존재 유무 등이 오류를 나타냈다.  

=>

```javascript
const likes = await Like.find({
      postId: postData,
      upmentId: upmentData,
      downmentId: downmentData,
    }).populate<{ userId: IUser }>("userId");

    let likesData: string[] | undefined;
    if (likes && likes.length > 0) {
      likesData = likes.reduce<string[]>((acc, it) => {
        if (it.userId && it.userId.email) {
          return [it.userId.email, ...acc];
        }
        return acc;
      }, []);
    } else {
      throw new Error('좋아요 정보를 찾을 수 없습니다.')
    }

```
