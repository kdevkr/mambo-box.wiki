```sh
./gradlew dependencies
```

build.gradle 또는 gradle.properties 에 선언하여 스프링 부트 의존성 버전을 변경할 수 있다.

```groovy
ext {
    set('angus-mail.version', '2.0.3')
    set('angus-activation.version', '2.0.2')
    set('jakarta-activation.version', '2.1.3')
    set('jakarta-mail.version', '2.1.3')
}
```

```properties
angus-mail.version=2.0.3
angus-activation.version=2.0.2
jakarta-activation.version=2.1.3
jakarta-mail.version=2.1.3
```

개인적으로 gradle.properties 보다는 build.gradle 내에 하나로 포함하고 있는게 나을 것 같다.