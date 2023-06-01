회사의 시스템은 로그인 시 비밀번호를 Base64로 인코딩하여 전달하는 것을 의도하도록 구현되었기 때문에 프론트엔드 UI 코드에서는 로그인 시 `Window.btoa` 함수를 사용하여 비밀번호를 Base64 형식의 문자열로 변환하여 전송하고 있었다. 회사 내 QA 엔지니어에 의해 발견된 내용으로 회원가입과 로그인 시 6자리 이상의 모든 문자를 사용할 수 있으므로 한글이나 이모지와 같은 2바이트로 구성된 문자가 포함될 수 있다. 이제는 많은 관계형 데이터베이스와 언어에서 이모지를 저장할 수 있도록 지원하기 때문에 이모지를 입력하여 등록하는 것은 문제가 되지 않지만 로그인의 경우 별도의 Base64 동작을 요구하기 때문에 로그인을 할 수 없는 상황이 만들어진 상태다.

#### Caused By
```javascript
DOMException: Failed to execute 'btoa' on 'Window': The string to be encoded contains characters outside of the Latin1 range.
```

자바스크립트의 btoa 함수는 1바이트의 바이너리를 아스키 코드로 변환하기 위한 용도이므로 **한글이나 이모지의 경우 2바이트로 구성**되기 때문에 허용 범위를 벗어난다. 자바스크립트에서 제공하는 btoa 함수를 단순히 Base64로 인코딩하는 함수로 생각하여 발생한 문제로 Base64로 인코딩하는 동작을 요구하는 것을 없애거나 솔루션을 찾아야한다.

#### Solutions
많은 프론트엔드 개발자가 참조하는 **MDN**에서는 [유니코드 문제](https://developer.mozilla.org/en-US/docs/Glossary/Base64#the_unicode_problem)에 대해서 이야기하고 [솔루션을 제안](https://developer.mozilla.org/en-US/docs/Glossary/Base64#solution_1_%E2%80%93_escaping_the_string_before_encoding_it)하고 있다. 별개의 대안으로는 [js-base64](https://github.com/dankogai/js-base64)가 있다.

> 자바스크립트의 문자열이 UTF-16로 표현된다는 것을 이제야 알게 되었다.

---
Base64 문제와 별개로 이모지를 비밀번호에 사용하는 것에 대한 의견을 작성한 글이 있다.
- [Should You Use Emojis in Your Passwords?](https://nordpass.com/blog/emoji-passwords/)
- [Why you should (not) use Emoji in your passwords](https://medium.com/@hvost/why-you-should-not-use-emojis-in-your-passwords-b8db0607e169)
