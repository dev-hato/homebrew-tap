# dev-hato Homebrew tap

[tfrbac](https://github.com/dev-hato/tfrbac)をHomebrewで配布しています。

```sh
brew install --cask dev-hato/tap/tfrbac
```

`--cask`を指定すると、[GoReleaserがリリース時に更新する定義](Casks/tfrbac.rb)を選べます。
ルートの[旧Formula](tfrbac.rb)は別のバージョンを参照しています。
インストール済みの版は`brew list --cask --versions tfrbac`で確認できます。

## リリースを確認する

配布先や生成方法を変える場合は、[tfrbacのGoReleaser設定](https://github.com/dev-hato/tfrbac/blob/main/.goreleaser.yaml)を変更します。
生成されたCaskのバージョン、OS・CPU別のファイル名、SHA-256が[リリース](https://github.com/dev-hato/tfrbac/releases)と一致することを確認してください。
