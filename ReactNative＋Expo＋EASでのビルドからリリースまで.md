## 概要
ReactNativeを使ったアプリケーション開発を行う上でのビルドからリリース方法までをまとめる

### 動作確認
コーディングを行いnpx expo start
```
npx expo start
```

### 開発用ビルド
nativeライブラリの変更などを行った際には開発用ビルドを行い動作確認をする必要がある
```
eas build --profile development --platform ios
```
上記コマンド実行後に動作確認用コマンドを実行することでnativeライブラリの変更の動作確認ができる
※開発用、本番用ビルドに関わらず30回/月を超えるビルドには１ビルドにつき2ドルかかるので注意

### 本番用ビルド
```
eas build --profile production --platform ios
```

### リリース
easを使ったリリースを行う
```
eas submit --platform ios --latest
```
※初回リリースやnativeライブラリの変更などを行った場合以外は後述のeas updateによって変更をリリースできる

### アップデート
初回リリースやnativeライブラリの変更などを行った際のアップデートは本番用ビルド→ストアでの審査の工程を経ずともeas updateコマンドによってアップデートが可能
```
eas update
```