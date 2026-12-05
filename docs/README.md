# Find-Me

## 기술 스택

Kotlin, Clean Architecture, Jetpack Compose, Material 3, Navigation Compose, Hilt, KSP, Coroutines, Flow, ViewModel, Retrofit, OkHttp, Kotlinx Serialization, Room, DataStore, Coil

소스와 Gradle에 들어와 있는 기술이다.

- **Kotlin, Clean Architecture** — `:app`, `:domain`, `:data`, `:presentation`. `domain`은 Android SDK 없는 JVM 모듈이고, 유스케이스는 `javax.inject`으로 주입한다.
- **Jetpack Compose, Material 3, Navigation Compose** — 화면과 `FindMeNavHost`. 이미지는 Coil, 시작 화면은 SplashScreen.
- **Hilt, KSP** — `FindMeApplication`, `@HiltViewModel`, `data/di`.
- **Coroutines, Flow** — `suspend` API, `StateFlow` UiState, Room과 DataStore의 `Flow`. 화면은 `collectAsStateWithLifecycle`로 구독한다.
- **Retrofit, OkHttp, Kotlinx Serialization** — `AbandonmentPublicApi`, `AnimalShelterApi`.
- **Room, DataStore** — 관심 동물, 최근 본 동물, 목록 보기 설정.

## 문서

| 폴더 / 파일 | 설명 |
| :--- | :--- |
| [planning/](./planning/) | 서비스 기획 |
| [CLEAN_ARCHITECTURE.md](./CLEAN_ARCHITECTURE.md) | 아키텍처 가이드 |
| [DESIGN_GUIDE.md](./DESIGN_GUIDE.md) | UI/UX 디자인 가이드 |
| [API_LIST.md](./API_LIST.md) | 공공데이터 API 목록 |
| [PUBLIC_DATA_API.md](./PUBLIC_DATA_API.md) | API 연동 가이드 |
