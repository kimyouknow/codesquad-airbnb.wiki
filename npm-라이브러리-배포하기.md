# 배포하기 전 알아야할 내용들

## npm 배포 개발과 배포 폴더 구분

`지정한 폴더(src/lib)`내의 js 코드를 babel이나 tsc로 js로 `변환`해주고 dist에 복사하여 올려서  `dist를 배포`하게 됩니다.

```bash
.
├── dist # npm에 배포할 빌드된 파일
├── public
│   └── index.html
├── src
│   ├── lib # npm에 올릴 파일(개발용)
│   ├── App.tsx # 개발과정에서 사용하는 엔트리파일
│   └── index.tsx # 개발과정에서 사용하는 엔트리파일
├── tsconfig.json # 개발과정에서 /src 아래 모든 파일에 적용하는 tsc 옵션
├── tsconfig-lib # 빌드할 때 src/lib에만 적용하는 tsc 옵션
├── webpack.js 
├── package.json 
├── package-lock.json
└── README.md
```

**개발환경**: webpack으로 빌드해서 컴포넌트 개발

**npm배포**: 컴파일 script명령어(babel, tsc)로 `/lib 폴더 내의 코드`만 dist폴더에 컴파일해서 `dist폴더 내의 코드만 배포`

```json
// package.json 
"scripts": {
    "dev": "webpack-dev-server --config webpack.development.js",
    "prod": "webpack-dev-server --config webpack.production.js",
    "build:dev": "webpack --config webpack.development.js",
    "build:prod": "webpack --config webpack.production.js",
    "publish:npm with babel": "rm -rf dist && mkdir dist && babel src/lib -d dist --copy-files",
    "publish:npm with tsc": "rm -rf ./dist && mkdir dist && tsc --project tsconfig-lib.json" 
},
```

# 에러

### 1. `npm publish` 이후 402에러

```bash
code E402
npm ERR! 402 Payment Required - PUT https://registry.npmjs.org/@kimyouknow%2freact-ts-modal - You must sign up for private packages
```

private package 로 퍼블리싱 하려고 해서 오류가 나는겁니다.(유료서비스)

`npm publish --access=public` 을 추가하면 해결

### 2. typescript 버전 배포

type 지정해보기

`에러1`: ****Cannot find module '' or its corresponding type declarations.ts(2307)****

배포한 react component를 현재 typescript 프로젝트에 적용하니까 에러가남. 

예를 들어, styled-component를 쓰려면 @types/styled-components같은 타입 라이브러리를 따로 설치해야함

`에러1 해결방법`:

- 일단 js만 지원하게 올리고 사용자가 declare 옵션으로 알아서 type지정해서 쓰게 하기
- @types 파일을 따로 만들어서 같이 올리기
- ✅ tscconfig.json에서 declaration으로 type을 지정해서컴파일하기

[Cannot find module '' or its corresponding type declarations.ts(2307)](https://kyounghwan01.github.io/blog/TS/React/dependency-install/#types-xxx-%EC%84%A4%EC%B9%98)

`에러2`: tsc 스크립트 미숙

index.d.ts파일에 declare로 type을 지정해주려고 하였으나 어려워서 다음 키, 밸류 값을 tsconfig.json에서 자동으로 type을 생성을 했습니다. 

```json
"declaration": true, // 컴파일 할 때, type을 자동으로 생성해줌
"outDir": "./dist", // 컴파일 결과를 내보낼 폴더
```

생성을 했는데 스크립트 명령어를 tsc로 이용하면 /src/lib폴더내에서 d.ts파일이 생성되고 이를 dist에 옮겨주는 동작이 안되어있습니다. 이를 해결하기 위하여 tsconfig base url을 `./lib`로 바꾸어 주어야하나 고민하였지만 그렇게 하면 개발환경에서 인식을 못합니다. 명령어를 다른것으로 주어야할 것 같습니다.

`에러2 해결방법`: 참고 [stackoverflow](https://stackoverflow.com/questions/35813033/typescript-ts5042build-option-project-cannot-be-mixed-with-source-files-on-a)

lib폴더에만 적용할 tsconfig.json파일을 만들어 npm script명령어 삽입하기

1. lib만 적용할 tsconfig-lib.json만들기 (자세한 옵션은 [https://geonlee.tistory.com/214](https://geonlee.tistory.com/214) 참고)

```json
// tsconfig-lib.json
{
  "extends": "./tsconfig.json",
  "include": ["src/lib"],
  "compilerOptions": {
    "declaration": true
  }
}
```

1. tsc cli 옵션 중 `—project`을 사용해 tsc를 적용할 tsconfig-lib.json을 적용

```json
"publish:npm with tsc": "rm -rf ./dist && mkdir dist && tsc --project tsconfig-lib.json" 
```

## 배포 방법

1. 직접 사용하는 패키지 내에 타입들을 지정하여 패키지 자체를 배포(우리가 선택한 방식)
2. `@types/~`와 같이 타입들을 지정한 것을 배포

1을 선택한 이유 :  tsconfig에서 declaration으로 간편하게 올릴 수 있어서 선택

## 추가적으로 학습해야하는 내용

- rollup이란?
- 트리쉐이킹이란?
- 유지보수를 어떻게 적절히할 수 있을까?
- 디자인, 기능 커스텀이 용이한가?
- 모듈 용량이 작은가? 안그래도 웹 앱 하나를 만드는 데 들어가는 라이브러리가 엄청 많으니, 최대한 가벼운 모듈을 찾아봐야 할 듯

## 참고자료

- [예시 레포](https://github.com/kimyouknow/react-modal-component/tree/feature/modal)
- https://blog.fildon.me/publishing-typescript-react-components-to-npm
- [세부적인 설정들 정리된 블로그](https://heropy.blog/2019/01/31/node-js-npm-module-publish/)
- https://heropy.blog/2019/01/31/node-js-npm-module-publish/
- [패키지 배포하기 (npm publish) - daleseo.com](https://www.daleseo.com/js-npm-publish/)
- [[ NPM ] TypeScript + React로 제작한 Component Library 배포하기 - velog](https://velog.io/@jjunyjjuny/NPM-TypeScript-React%EB%A1%9C-%EC%A0%9C%EC%9E%91%ED%95%9C-Component-Library-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0)
- [npm publish 402에러 해결하기 - tistroy](https://sub0709.tistory.com/117)
- https://github.com/codesquad-members-2022/airbnb/pull/81
- https://github.com/codesquad-members-2022/airbnb/pull/181