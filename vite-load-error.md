```
TypeError: Failed to fetch dynamically imported module
```

> 새로운 배포가 시작되면 호스팅 서비스에서 이전에 배포된 에셋을 삭제할 가능성이 있습니다. 그 결과, 새로운 배포 이전에 사이트를 방문했던 사용자는 임포트 에러를 마주할 수 있습니다. 이 에러는 사용자의 기기에 존재하는 에셋이 만료되었음에도, 이에 대응하는 이전의 청크를 임포트하려고 하기 때문에 발생합니다. 위 이벤트는 이러한 상황을 해결하는 데 사용이 가능합니다.

- https://ko.vite.dev/guide/build#load-error-handling
- https://github.com/vitejs/vite/issues/11804#issuecomment-1406182566

#### Backend Integration

Vite 프로젝트를 빌드한 결과를 백엔드 서버 애플리케이션에 포함하여 배포 시 새로운 릴리즈에 대해 백엔드 서버 애플리케이션이 다시 배포될 때 사용자는 이전에 응답받은 index.html 파일에 포함된 빌드 에셋을 참조하여 동적으로 모듈을 요청한다. 백엔드 서버 애플리케이션에는 새로운 릴리즈에 대한 빌드 에셋만을 포함하고 있으므로 사용자는 이전 버전에 대한 Vite 프론트 모듈을 로드할 수 없다.