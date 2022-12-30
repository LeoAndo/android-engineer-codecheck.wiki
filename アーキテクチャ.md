アプリのアーキテクチャは以下のガイドラインを意識しています。<br>
https://developer.android.com/topic/architecture<br>

## 実装メモ
- API KEYなどの秘匿情報は、 `local.properties`で管理する運用にしています。
- ui layer
  - ComposeのPreviewを行いやすくするために、StatelessなComposableを作成しています。
  - シンプルなロジックであればViewModelで直接Repositoryを呼び出します。
  - エラーハンドリング(try catch)はViewModelで行います。
  - [Threading](https://developer.android.com/jetpack/guide/ui-layer#threading-concurrency)
  - ViewModel はStateHolderに該当します。シンプルな画面であれば、ViewModelなしで、`androidx.compose.runtime.saveable.rememberSaveable`を使う手もありかもしれない。

- domain layer
  - Android APIに依存しない、Pure Kotlinで実装する運用にしています。
  - [Threading](https://developer.android.com/jetpack/guide/domain-layer#threading)
  - Usecaseは、Dispatchersに(Default Thread)を使う運用にします。
  - Model(Serialize)はこのレイヤで持つ. Parseable使うとAndroid APIに依存しちゃうけど、どっちがいいか..。
  - ViewModelで同じロジックを作成したり、複数のRepositoryを呼び出してViewModelの処理が肥大化する場合はXXXUseCaseクラスを作成し処理を切り分ける運用にする。
    - https://www.youtube.com/watch?v=gIhjCh3U88I

- data layer
  - 小規模アプリでは、`domain entity` と `mapper`は不要かもしれない。`data entity`を直接UIレイヤーで使う。
    - https://www.youtube.com/watch?t=79&v=cfak1jDKM_4&feature=youtu.be
  - 異常系は、シールドクラスで作成したカスタムExceptionをthrowさせる。シールドにしておくとUIレイヤー側でチェック漏れを防げる。
  - [Threading](https://developer.android.com/jetpack/guide/data-layer#threading)
  - Repository or DataSourceには、Dispatchersに(IO Thread)を使う運用にします。
- Proguard / R8
  - Stableのライブラリを使わないと、本番リリース時に思わぬトラブルを招くので、alpha版のライブラリは極力使わない。
  - 以前、Navigationライブラリのalpha版利用時に痛い思いをした。https://github.com/LeoAndo/AndroidAppTemplate/issues/40#issue-925121453