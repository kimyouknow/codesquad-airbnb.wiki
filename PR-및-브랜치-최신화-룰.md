> PR요청도 중요하지만 브랜치를 어떤 방법으로 최신화해야 깃로그가 깔끔하게 남을지 고민했습니다. 이번 프로젝트에서 merge vs merge --squash vs rebase를 다양하게 시도해보면서 비교해볼 생각입니다. 

# PR

### `origin pr요청`

origin/feature브랜치로 작업하던 내용을 origin/develop-FE pr요청

origin/develop-FE 브랜치로 작업하던 내용이 완료되면 origin/develop pr요청

### `upstream pr요청`

origin/develop-FE → upstream/eden-dori로 pr요청

# 브랜치 최신화

### `origin pr 이후 최신화`

origin/develop이 최신화되면 origin/develop-FE(BE)로 최신화

upstream을 가져오는 경우와 다르게 적용하면 꼬일수도 있고 일관성만 유지하면 된다고 생각하였고 하단에서 merge로 할지 rebase로 할지 결정

### `upstream pr 이후 최신화`

upstream/eden-dori → origin/develop로 최신화

이후 origin/develop → origin/develop-FE(BE)로 각각 최신화

### `브랜치 최신화할 때 rebase ? merge ? merge—squash`

현업에서 어떻게 최신화를 하는지? 

`테스트`: origin내의 브랜치 사이에서 최신화할때 merge나 rebase를 다르게 적용해보기