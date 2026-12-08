# DaggerCoroutines

A small Android app that fetches a product list from a REST API and shows it on screen. It demonstrates **Dagger 2 dependency injection** working together with **Kotlin Coroutines**, **Retrofit** and **MVVM**.

## Why this project matters

Dependency injection is how production Android apps keep code testable and loosely coupled. This repo shows the core Dagger 2 setup done by hand, without Hilt, so every piece of the wiring is visible:

- a `@Component` that owns the object graph,
- a `@Module` that provides singletons,
- constructor injection through `@Inject`,
- field injection into the `Activity`.

## What it demonstrates

| Concept | Where |
| --- | --- |
| Dagger component and injection into `MainActivity` | `di/AppComponent.kt` |
| `@Provides` and `@Singleton` for Retrofit and the API service | `di/NetworkModule.kt` |
| Retrofit with a `suspend` API call | `network/ApiService.kt` |
| Repository exposing `LiveData` | `repo/ProductRepository.kt` |
| ViewModel started on `viewModelScope` with `Dispatchers.IO` | `viewmodels/MainViewModel.kt` |
| Custom `ViewModelProvider.Factory` created by Dagger | `viewmodels/MainViewModelFactory.kt` |
| Component built once in the `Application` class | `MyApplication.kt` |

## Architecture

```text
MainActivity
  -> MainViewModel (via MainViewModelFactory)
    -> ProductRepository
      -> ApiService (Retrofit)  ->  https://fakestoreapi.com/products
```

`ProductRepository` calls the API and posts the result into `LiveData`. The Activity observes it and renders the product titles.

## Tech stack

- Kotlin, Coroutines
- Dagger 2 (kapt)
- Retrofit + Gson
- AndroidX ViewModel and LiveData
- Room dependencies are declared but not used yet

Min SDK 24, target SDK 33.

## Possible next steps

- Show errors and loading state in the UI.
- Replace the plain `TextView` with a `RecyclerView`.
- Cache products with Room (the dependency is already included).
- Migrate from Dagger to Hilt.

## Run

Open the project in Android Studio and run the `app` configuration on an emulator or device. The app needs internet access to reach the sample API.

