# Adapter: Flutter / Dart

**Detect first, then follow.** Identify the state management (BLoC/Cubit, Riverpod, Provider, GetX, MobX, setState), the architecture (feature-first, clean architecture layers, MVC/MVVM), DI (get_it, injectable, Riverpod), routing (go_router, auto_route, Navigator) and networking (Dio, http, Retrofit) the project already uses. Do not introduce a second one.

## Checks
- **Generated code**: `*.g.dart`, `*.freezed.dart`, `*.gr.dart`, `*.config.dart`, `firebase_options.dart`, l10n output — change the annotated source or config and run `dart run build_runner build --delete-conflicting-outputs` (or the project's script). **FlutterFlow**: code it regenerates is owned by the FlutterFlow editor; changes belong in FlutterFlow itself or in its custom code / custom widgets / custom actions areas. If you can't regenerate, the change is Not verified — say what to regenerate, where to make the change in the FlutterFlow editor (page → widget → action, or the Custom Code file; "Not identified" for any part the evidence doesn't show) and the exact on-device check (screen, action, expected result).
- **Lifecycle**: work started in `initState` / `build` / `didChangeDependencies`; `build` must stay pure — no API calls, no subscriptions. Duplicate requests usually mean something is created or triggered in `build`, a provider/bloc is recreated on rebuild, or an event fires on both init and resume.
- **Disposal**: controllers, streams, subscriptions, timers, animation controllers disposed; no `setState`/`emit` after dispose or close; `mounted` / `context.mounted` checked after `await` before using `context`.
- **State**: immutable state with `copyWith` and value equality where the project uses it; loading / success / failure each represented; errors don't leave a spinner running forever.
- **Rebuilds**: `const` constructors, narrow `BlocBuilder`/`Consumer`/`select`, no heavy work in `build`, `ListView.builder` for long lists.
- **Async**: missing `await`, unhandled futures, `FutureBuilder` futures created inside `build`.
- **Platform**: Android/iOS permissions and usage strings, min SDK, RTL (`EdgeInsetsDirectional`, `AlignmentDirectional`), text scaling, safe areas.
- **Layers** (if the project uses clean architecture): presentation doesn't import data sources; domain has no Flutter or package-specific types; models map to entities at the boundary.

## Verify with
`flutter analyze`, `dart format --set-exit-if-changed .` (if the project enforces it), `flutter test`, and a debug run on the affected platform when possible. Report which platform you actually ran.
