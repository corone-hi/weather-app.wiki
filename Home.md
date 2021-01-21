# cat-age
MY Project


* React Native
* Expo


### 리액트네이티브 이미지 사용

```
import { Image } from 'react';

<Image source={{uri: 'https://image-souce.com/awesomeImage'}} />

<Image source={require('./img/myCoolImage.png')} />
```

```

class ImageExample extends Component {
  render() {
    return (
      <View>
        <Image style={{width: 30, height: 30}}
          source={{uri: 'http://facebook.github.io/react/img/logo_og.png'}}
        />
      </View>
    );
  }
}

```

🔴width와 height를 주지 않으면 화면에 나타나지 않는다


### 폰트 변경
https://smok95.tistory.com/264